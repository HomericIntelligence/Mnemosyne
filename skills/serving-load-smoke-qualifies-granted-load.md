---
name: serving-load-smoke-qualifies-granted-load
description: "Make a bounded live serving smoke the user-facing qualification of a granted model load, and keep the configuration validation record as traceability. Use when a load prints an administrator qualification warning after the model serves, a comment or formatting edit makes a validation record stale or blocks a report, a cold zero-floor pool reads off before its replica starts, or a probe exception exits a granted load."
category: architecture
date: 2026-12-21
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [serving, load, smoke-test, qualification, validation-record, recipe-digest, traceability, stale-warning, bounded-wait, cold-start, fail-open, probe-isolation]
---

# Serving Load Smoke Qualifies a Granted Load

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-21 |
| **Objective** | Qualify a loaded model by live serving proof, without binding a validation record to raw configuration bytes or letting a probe fail a granted load. |
| **Outcome** | Operational. The record binds the parsed recipe and reports drift as a pending warning. A granted load polls a bounded wait through cold states and sends one short request. An answer suppresses the administrator qualification warning, and a probe failure changes no load result. |
| **Verification** | verified-local: focused behavior tests cover comment-only recipe edits, extended recipes, stale report severity, cold-pool state sequence, probe exceptions, and finite wait validation. |

## When to Use

- A load completes and a validation warning tells the user to run a separate administrator qualification command, although the model serves.
- A validation record hashes raw configuration file text. A comment, whitespace, or formatting edit rotates the identity and marks the record stale.
- A stale record maps to a blocking failure in a report or load path.
- A cold zero-floor pool reads `off` with zero live, floor, and pending replicas before the supervisor submits its replica.
- A post-grant smoke or probe can raise an exception or return a nonzero exit after the state change succeeded.
- A new default wait is added to a command that scripts run inside their own time limits.

Do not use this entry for release acceptance or model-quality claims. Use
[containerized-serving-smoke-verification](containerized-serving-smoke-verification.md)
for sealed image pre-gate evidence and
[fleet-model-smoke-validation](fleet-model-smoke-validation.md) for a multi-model
sweep with no wait budget. Use
[autoscaled-replica-demand-probing](autoscaled-replica-demand-probing.md) when a
metadata read creates no demand and the client must send demand probes to start
a pool. Use
[runtime-component-checks-degrade-not-stop](runtime-component-checks-degrade-not-stop.md)
for general post-launch component checks and
[provenance-absence-warns-when-digest-check-remains](provenance-absence-warns-when-digest-check-remains.md)
for optional provenance admission. Pre-launch trust checks and request-time
authorization stay fail-closed.

## Verified Workflow

### Quick Reference

```text
record role    validation record = traceability of the last accepted recipe; not a seal
record digest  parsed canonical recipe from one tolerant parse; never raw file bytes
drift          recipe changed -> stale = pending warning; invalid -> fail
grant          keep the load result; run the smoke after the state change is granted
wait           finite bound (default 300 s); poll while the status record is readable
states         poll through off, starting, pending while the record is readable
end early      only absent, unreadable, stale, or malformed record
probe          one short completion; catch Exception; report one line
qualification  smoke answered -> suppress the administrator qualify warning
record write   none; a client probe does not assert a server-side supported state
callers        scripts with their own time limit pass an explicit skip or bound
```

### Suggested Approach

1. **Separate traceability from qualification.** The validation record shows
   the last accepted recipe and its proof. It is not a seal or an admission
   gate. Live serving proof decides the user-facing qualification. A stale
   record is a warning or pending row. An invalid record remains a failure. An
   older reader can still map stale to failure until it is upgraded. State
   that cross-release behavior in the compatibility record.

2. **Bind the record to the recipe, not the file bytes.** Build one digest from
   the parsed recipe and keep the settings digest in its own record field. A
   comment, whitespace, key order, or formatting edit must keep the recipe
   digest. A change to a recipe field must rotate it. Do not compare the
   settings digest with a separate pool pin value. Use the same tolerant parse
   that the reader and writer already use. Do not add a strict second parse for
   hashing, because a field added by a newer release must stay readable. See
   [tolerant-reader-cross-version-records](tolerant-reader-cross-version-records.md)
   and
   [cross-host-identity-divergence-volatile-hash-inputs](cross-host-identity-divergence-volatile-hash-inputs.md).

3. **Report drift as pending, not blocked.** Map the stale state to a pending
   row or warning with a message to record the new recipe, not to seal it. A
   real recipe change blocks no load or report and stops no running pool. Keep
   an invalid record as a failure. If a release still maps stale to failure,
   record that limit instead of claiming equal behavior.

4. **Grant first, then verify.** When the load grant writes desired state and a
   hold, keep its result. The smoke is a separate client verdict. It writes no
   validation record and grants no release acceptance. An answer proves serving
   for this operation. It does not assert a server-side `supported` state. Set
   a finite wait bound (default 300 s; 0 skips the smoke) and reject non-finite
   values at parse time.

5. **Wait through the cold states.** Read the serving predicate from the status
   record: a fresh observation within its freshness bound, state `serving`, and
   at least one live replica. Read freshness fields from the observation
   wrapper and state and counts from the model row. A cold zero-floor pool
   reports `off` with zero live, floor, and pending replicas until the
   supervisor reconcile pass submits its replica. The load answer can arrive
   before that pass. Poll for the whole bound while the record is readable. End
   early only when waiting cannot change the record: it is absent, unreadable,
   stale, or malformed. A behavior test must record the observed state sequence
   (`off -> starting -> serving`), not only a final `serving` fixture.

6. **Isolate the probe result.** Catch every exception at the probe boundary.
   An invalid URL or a decode error is not in the HTTP error family, so a
   narrow catch lets it escape and ends a granted command with failure. Map a
   timeout, transport, URL, or decode failure to one probe result line. It never
   changes the granted result or exit status and never stops the pool. A probe
   after a grant is not a fail-closed check. See
   [runtime-component-checks-degrade-not-stop](runtime-component-checks-degrade-not-stop.md).

7. **Choose the user-facing line.** On an answered smoke, print the success line
   and suppress the administrator qualification warning. On a missing answer or
   a skipped smoke, print one user-facing retry action. Include the validation
   warning only when the record still applies. Do not print an administrator
   command as the only user remedy.

8. **Enumerate scripted callers.** Search every scripted invocation of the
   command. Each caller with its own job or subprocess time limit must pass an
   explicit skip (`--smoke-wait 0`) or a bound that fits its timeout. A new
   default wait can exceed a job limit and cut the operation short. An older
   client rejects an unknown new option, so a script that passes it requires
   the packaged client from the same release. State this compatibility
   boundary in the change.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Attempt 1 | Hash the raw configuration file text for the validation record. | A comment edit rotated the identity. The record reported stale and mapped to a blocking failure, so a report exited nonzero although the model served. | Hash the parsed canonical recipe. Keep comments and formatting outside identity. |
| Attempt 2 | Compute the recipe digest with a second strict parse. | A recipe that a newer release extended was refused in a reader. The validation command exited with a usage error instead of writing its report. | Compute the digest from the same tolerant parse as the reader and writer. One parse also keeps the digest and fields from one file state. |
| Attempt 3 | Keep waiting only while the pool state is `starting`. | A cold zero-floor pool reads `off` (live=0, floor=0, pending=0) until the supervisor reconcile pass submits its replica. The load answer arrived before that pass, so the wait ended on the first read and the smoke did not run. | Poll through all pre-serve states while the record is readable. End early only when waiting cannot publish a record. |
| Attempt 4 | Catch one HTTP error family in the probe. | An invalid URL error was not a member of that family. It escaped the probe and ended a granted load with exit 1. | Catch every exception at a post-grant probe boundary and report it as a probe result. |
| Attempt 5 | Accept any floating-point wait value. | A non-finite wait skipped the polling logic and took neither the finite-wait branch nor the validation line. | Reject non-finite wait values at parse time, as with other timed options. |
| Attempt 6 | Update two of three script callers for the new wait option. | The third caller ran inside a job time limit with no budget for the new default wait. | Enumerate every scripted caller and set an explicit skip or bound for each. |

## Results & Parameters

### Configuration

```yaml
validation_record:
  recipe_digest: parsed_canonical_recipe_from_one_tolerant_parse
  settings_digest: separate_traceability_field_not_pool_pin
  recipe_unchanged_by: [comments, whitespace, formatting, key_order]
  recipe_changed_by: [recipe_field_edit]
  stale_state: pending_warning
  invalid_state: fail
load_smoke:
  wait_flag: --smoke-wait
  default_seconds: 300
  skip_value: 0
  finite_required: true
  serving_predicate:
    observation_fresh: true
    state: serving
    live_replicas_min: 1
  continue_while_readable: [off, starting, pending, queued]
  end_early_states: [absent, unreadable, stale, malformed]
  probe:
    request: one_short_completion
    catch: Exception
    result_line: one
    changes_exit_status: false
    stops_pool: false
  record_write: none
  server_supported_claim: none
callers_with_own_time_limit:
  action: pass_explicit_skip_or_fitting_bound
```

### Expected Output

- A comment or formatting edit does not rotate the recipe digest. A recipe
  field edit rotates it.
- A stale validation record produces a pending warning and blocks no load or
  report. An invalid record still fails.
- A cold pool wait polls through `off` and reaches `serving` inside the bound
  when the replica starts.
- An answered smoke prints the serving success line and no administrator
  qualification warning.
- A probe exception becomes one probe result line and leaves the granted load
  result unchanged.
- Each scripted caller with its own time limit passes an explicit skip or a
  fitting bound.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Anonymized inference-serving control plane | Change with focused behavior tests and merged pull requests | Recipe digest ignores comments and formatting; stale record reports pending; extended recipe stays readable; cold pool sequence `off -> starting -> serving` is covered; probe exception changes no load result; see [notes.md](serving-load-smoke-qualifies-granted-load.notes.md). |

## References

- [Runtime component checks degrade, they do not stop](runtime-component-checks-degrade-not-stop.md)
- [Provenance absence warns when a digest check remains](provenance-absence-warns-when-digest-check-remains.md)
- [Tolerant reader for cross-version records](tolerant-reader-cross-version-records.md)
- [Cross-host identity divergence from volatile hash inputs](cross-host-identity-divergence-volatile-hash-inputs.md)
- [Containerized serving smoke verification](containerized-serving-smoke-verification.md)
- [Fleet model smoke validation](fleet-model-smoke-validation.md)
- [Autoscaled replica demand probing](autoscaled-replica-demand-probing.md)
- [Receipt wait exceeds decision cadence](receipt-wait-exceeds-decision-cadence.md)
