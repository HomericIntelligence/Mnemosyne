---
name: before-after-comparison-baseline-validation
description: "Report a mutation's or probe's effect only when both the before and the after observation are valid. Use when a harness or script compares state snapshots taken before and after a mutating command, when each snapshot records its own exit status, when a difference between the two snapshots is the only evidence that the mutation worked, when a negative control must prove the comparison cannot pass on a failed baseline, or when live counter snapshots come from a service that can rotate its process or generation between observations."
category: testing
date: 2026-12-30
version: "1.1.0"
user-invocable: false
verification: verified-local
tags:
  - before-after-comparison
  - baseline-validation
  - false-pass
  - mutation-verification
  - read-back
  - snapshot-digest
  - fail-closed
  - negative-control
  - test-harness
  - live-process-identity
  - generation-roll
  - process-start-time
  - metrics-endpoint
  - draining-generation
  - rebaseline
---

# Validate Both Sides of a Before/After Comparison

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-30 |
| **Objective** | Stop a comparison harness from reporting an effect when an observation failed or when the two observations do not belong to the same live process. |
| **Outcome** | The harness checks the recorded exit status of both snapshots, fails before the mutation runs when the baseline is invalid, and binds live counter snapshots to one process identity. A deterministic negative control proves the guard. |

A harness that proves an effect by comparing state before and after a mutation
has two observations, not one. The comparison is valid only when both
observations succeeded. A snapshot helper usually records its command's exit
status and returns success so the run can continue. If the harness checks only
the after snapshot, a failed baseline and a healthy after snapshot always
differ. The harness then reads the difference as the effect and reports a pass.
The failure of the baseline becomes a false positive.

A digest or content difference proves an effect only when the baseline is a
real observation of the state. An absent, partial, or failed observation is
not a baseline.

A live service adds a second validity condition. It can roll its process or
generation between the two observations, and the old process can remain
draining and still answer on its old metrics endpoint. Two snapshots from
different processes, or a counter delta across a generation boundary, do not
measure one effect. Bind both snapshots to one process identity, and start a
new baseline when that identity changes.

## When to Use

- A script records state (exit code, digests, file hashes, JSON snapshot)
  before and after a mutating command, and compares the two records.
- The snapshot helper returns success by design, so its own status cannot
  signal a failed read.
- A mutation test, live sweep, or reconciliation step reports `changed`;
  this is the only evidence that the mutation worked.
- A read-back can fail before the mutation, for example when a service is
  down, a socket is missing, or a credential file is absent.
- A control or negative test must show that the comparison cannot pass
  against the pre-fix implementation.
- Live counter snapshots are taken before and after probes or requests on a
  service that can restart, hot-swap, or drain an old generation during the
  observation window.
- A runtime record names the current generation, process start time, or
  metrics endpoint, and that identity can change while evidence is collected.

## Verified Workflow

### Quick Reference

Record the status inside the bundle, and check it before you trust either
side:

```bash
# The snapshot always returns 0 so the run continues.
# It stores the observed command status in the bundle.
snapshot() {
  local bundle="$1"; shift
  local status
  "$@" >"$bundle.stdout" 2>"$bundle.stderr"
  status=$?
  {
    printf 'exit=%s\n' "$status"
    printf 'stdout=%s\n' "$(sha256sum <"$bundle.stdout" | cut -d' ' -f1)"
    printf 'stderr=%s\n' "$(sha256sum <"$bundle.stderr" | cut -d' ' -f1)"
  } >"$bundle"
  return 0
}

# Print the recorded status, or nothing when the bundle is malformed.
snapshot_exit() {
  local key value
  while IFS='=' read -r key value; do
    if [[ "$key" == "exit" ]]; then printf '%s' "$value"; return 0; fi
  done <"$1"
}
```

Then compare only after both checks pass:

```bash
before_exit="$(snapshot_exit "$before")"
if [[ "$before_exit" != "0" ]]; then
  fail "pre-mutation read-back failed with exit=${before_exit:-absent}"
  return 0   # do not run the mutation; there is no baseline
fi
run_mutation
after_exit="$(snapshot_exit "$after")"
[[ "$after_exit" == "0" ]] || { fail "post-mutation read-back failed"; return 0; }
cmp -s "$before.bundle" "$after.bundle" && fail "no observed change"
pass "effect observed"
```

For live process metrics, record the process identity in each snapshot. Derive
the metrics endpoint from the current runtime record for every snapshot. Do not
reuse an endpoint from an earlier observation.

```bash
# Placeholders: read_current_identity, derive_metrics_url, and read_metric
# belong to the target service.
before_generation="$(read_current_identity generation)"
before_start="$(read_metric "$(derive_metrics_url)" process_start_time_seconds)"
# Capture the before counters here.
after_generation="$(read_current_identity generation)"
after_start="$(read_metric "$(derive_metrics_url)" process_start_time_seconds)"
# Capture the after counters here.

[[ "$before_generation" == "$after_generation" &&
   "$before_start" == "$after_start" ]] ||
  fail "process identity changed; collect a new baseline"

# Compare counter deltas only for one matching identity pair.
```

### Suggested Approach

1. **Make each snapshot carry its own status.** The helper cannot fail the
   run, so the status must travel with the data. Store it in the same bundle,
   record, or JSON object that holds the digests, and include it in that
   bundle's digest.
2. **Validate the baseline before the mutation.** Parse the recorded status.
   Fail the case and skip the mutation when the status is non-zero, missing,
   or unparsable. A skipped mutation is a stated failure, not a deferred case.
3. **Validate the after observation with the same parser.** Use one helper
   for both sides. Two parsers drift, and one of them will accept a malformed
   bundle.
4. **Compare only the measurements, not the status lines.** Digest stdout,
   stderr, and any output files separately. Do not let a status line make two
   equal observations differ.
5. **Report the observed value with the verdict.** A pass states the before
   and after values. A failure states which read failed and its exit code.
6. **Prove the guard with a negative control.** Add a fake client mode whose
   first read fails and whose later reads succeed. Run the old implementation
   and confirm it reports a pass; run the fixed harness and confirm it fails
   before the mutation. A control that passes under both implementations
   proves nothing.
7. **Bind live snapshots to one process identity.** Include the generation and
   process start time in each snapshot. Re-read the runtime record and derive
   the metrics endpoint for each capture. An old draining process can keep
   answering on its old endpoint after the replacement becomes active, so an
   endpoint that still responds is not proof of one process. A cached status
   record can also stay stale while the process has rolled; read the live
   identity metric and metrics source, not only the status text. Compare
   snapshots only when both identity values match.
8. **Start a new baseline after a process or generation change.** When the
   process start or generation changes between snapshots, keep the old bundle
   as historical evidence and collect a new before/after pair against the new
   process. Do not subtract counters across processes or generations. Report
   the handoff and the new identity. An external handoff needs no local restart
   command, and unchanged configuration values do not block the new baseline.
9. **Report the limits of the counter delta.** Do not record a series that was
   absent before the probe as a zero baseline. When other traffic moves the
   same series during the window, report the observed movement and do not
   claim an exact single-request delta.

Edge conditions:

- Prefer a comparison that fails closed on a missing status. `[[ -z "$x" ]] &&
  fail` is explicit; `[[ "$x" == "0" ]] || fail` also fails closed because an
  empty value is not `0`.
- If the baseline read has a retry policy, apply it before you declare the
  baseline failed. A transient refusal can be retried; a permanent one must
  stop the case.
- The same rule applies to a comparison against a stored earlier record, not
  only to a read taken in the same run.
- A counter decrease starts a new baseline even when the identity values
  appear unchanged.
- Do not compare a snapshot without a process identity to one with a process
  identity. Add the identity to both sides, or collect a fresh pair.
- A service can roll its process without a local restart command. Record the
  observed identity change and report the new baseline. Do not present an
  external handoff as your own restart.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Check only the after snapshot | The harness compared digests and validated the post-mutation read. | A failed baseline and a healthy after snapshot differ, so the case passed with `changed` even though the state was never observed before the mutation. | A comparison is valid only when both sides are valid. Validate the baseline before the mutation. |
| Trust the snapshot helper's status | The caller assumed the helper's return code reported a failed read. | The helper always returns 0 by design so the sweep continues after one failed case. | Store the observed status in the artifact and parse it at the decision point. |
| Add a positive control only | The control used a client that always succeeded. | The control passed under the broken harness too, so it could not detect the missing baseline check. | The negative control must fail against the pre-fix implementation. |
| Reuse a saved metrics endpoint across a generation handoff | The harness derived the endpoint once and compared snapshots before and after a process roll. | The old process stayed draining and its endpoint still returned counters; the replacement used a new process start and new counter values. | Derive the endpoint from the current runtime record for each snapshot. Compare generation and process start, and start a new baseline when either changes. |
| Subtract counters across a process restart | The harness compared an earlier baseline with a later snapshot after the process start changed. | The counter values came from two processes, so the delta mixed a reset baseline with new traffic. | Keep the earlier bundle as historical evidence. Collect a new before/after baseline on one process. |

## Results & Parameters

### Configuration

- Snapshot bundle format: one `key=value` line per measurement, including
  `exit`.
- Baseline policy: a non-zero, absent, or malformed status fails the case
  before the mutation runs.
- Live identity fields: `generation`, `process_start`, and `metrics_endpoint`.
- Endpoint source: the current runtime record for each snapshot.
- Action on identity change: preserve the old bundle as historical evidence,
  collect a new before/after pair, and subtract no counters across processes.
- Delta reporting: record an absent series as absent, not as zero; do not
  claim an exact single-request delta when other traffic moved the same series.
- Comparison policy: digest the streams and files, not the status lines.

### Expected Output

- Invalid baseline: `FAIL <case>: pre-mutation read-back '<leaf>' failed with
  exit=<code>; the effect cannot be verified, so the mutation did not run`.
- Valid case: `PASS <case>: <before> -> <after>`.
- Valid live case: `PASS <case>: generation=<id> process_start=<value>;
  <before> -> <after>`.
- Identity changed: `FAIL <case>: process identity changed
  (<before> -> <after>); collect a new baseline`.
- Unchanged state after a successful mutation: `FAIL <case>: no observed
  change`.

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| An internal operator CLI repository | Live sweep harness with deterministic controls | The baseline check was added after review found the false pass. The new control fails against the pre-fix script and passes after the fix. |
| An internal LLM-serving deployment | Live scheduler counter probes across an external generation handoff | A draining old generation still served its old metrics endpoint after the replacement became active. The replacement endpoint and process-start gauge gave a fresh valid baseline. See [notes.md](before-after-comparison-baseline-validation.notes.md). |

## References

- [Shell negation exit-status capture](shell-negation-exit-status-capture.md)
- [Backup before state mutation](backup-before-state-mutation.md)
- [Post-merge CI failure attribution](post-merge-ci-failure-attribution.md)
- [Prove replica routing by counter delta](replica-routing-proof-by-counter-delta.md)