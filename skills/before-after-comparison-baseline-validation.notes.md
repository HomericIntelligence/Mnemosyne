# Notes: before-after-comparison-baseline-validation

Supporting evidence for the main entry. The main entry holds the rule. This
file holds the case detail and the control design.

## The false pass

A live sweep verified each mutating command by taking a read-back bundle
before the mutation and again after it. The bundle held these lines:

```text
exit=<status of the read-back command>
stdout=<sha256 of stdout>
stderr=<sha256 of stderr>
file=<sha256> <path>      # or absent=<path>
```

The snapshot helper always returned 0, because one failed case must not stop
the run. The case logic compared the before and after bundles with `cmp -s`
and reported `PASS ... changed` when they differed. It validated only the
after bundle's `exit=` value.

The defect: the before bundle and the after bundle always differ when the
before read failed, because the `exit=` line differs. A read-back that failed
before the mutation and succeeded after it produced exactly the output that
the harness treated as evidence of the mutation's effect. The mutation never
had a baseline.

## The fix

One parser prints the recorded status:

```bash
snapshot_exit() {
  local key value
  while IFS='=' read -r key value; do
    if [[ "$key" == "exit" ]]; then printf '%s' "$value"; return 0; fi
  done <"$1"
}
```

If the bundle has no `exit=` line, the function prints nothing and the
comparison with `0` fails. Both the before check and the after check use this
function.

The before check runs before the mutation and returns from the case:

```bash
before_exit="$(snapshot_exit "$before")"
if [[ "$before_exit" != "0" ]]; then
  report_fail "$id" ... \
    "pre-mutation read-back '$read_back' failed with exit=$before_exit; the effect cannot be verified, so the mutation did not run; inverse: ..."
  return 0
fi
```

The after check reuses the helper. The old inline `while` loop was removed,
so the two sides cannot drift.

## The negative control

A deterministic fake client gained a mode in which the first read-only call
fails with the transport-unavailable status and every later read-only call
succeeds. The failure count is kept in a state file that the driver removes
before each run.

The control asserts:

- exit status 1 for the run;
- exactly one failed case, the mutating one;
- the message contains `pre-mutation read-back '<leaf>' failed with exit=<code>`;
- no mutation state file exists, so the mutation did not run.

Non-vacuity: against the pre-fix script, the pre-snapshot failure created the
state file, the post-snapshot succeeded, `cmp` differed, and the case reported
`PASS ... changed`. The control therefore fails on the old code. The control
was verified both ways.

## Why a positive-only control is not enough

The first control suite used a healthy fake client for the mutation case and
confirmed `PASS`. That control passes on the broken implementation too,
because the broken implementation also reports `PASS`. A control that cannot
distinguish the fixed harness from the broken one is not evidence. Add the
failure mode to the fake client and assert the fixed verdict.

## Live process identity and a new baseline

A live counter comparison used scheduler admission metrics on one serving
gateway generation. Each snapshot recorded UTC time, release identity, process
start time, generation, metrics endpoint, and the selected class counters. The
before and after snapshots of the first evidence window had one process start
time and no counter decreased.

After that window and before the report, an external handoff replaced the
gateway generation. Release identity, source, configuration classes, and their
values did not change. The old generation stayed alive for several minutes
while it drained. Its old metrics endpoint still answered and its counters
still changed from traffic. The replacement generation had a new endpoint and a
new process start time.

The original evidence bundle stayed in place as historical evidence. A fresh
baseline and after-snapshot pair was collected against the replacement
generation. The endpoint was derived again from the current runtime record for
each snapshot. Every new snapshot had the same generation and process start
time, no admission counter decreased, and the selected probes returned success.
The report named the external handoff, the new baseline, and the unchanged
configuration values. No local restart command ran.

A class counter series was absent before its probe and was recorded as absent,
not as zero. Concurrent background traffic moved other class series during each
window, so the report named the observed movement and did not claim an exact
single-request delta. During the earlier evidence window, the cached public
status stayed stale while the live process identity and metrics were readable;
the next baseline used the live identity.

General rule from the case: bind each live snapshot to its process start time
and generation; derive the endpoint from the current runtime record; and start
a new baseline when either identity value changes. Do not subtract counters
across processes or generations.

## Related rules

- [shell-negation-exit-status-capture](../skills/shell-negation-exit-status-capture.md)
  covers losing the real status through `!`. This entry covers a status that
  is recorded correctly but never read at the decision point.
- [backup-before-state-mutation](../skills/backup-before-state-mutation.md)
  covers the restore-side obligation. This entry covers the verification side.
- [replica-routing-proof-by-counter-delta](../skills/replica-routing-proof-by-counter-delta.md)
  covers per-replica topology changes and rerunning a routing probe against the
  current replica set.