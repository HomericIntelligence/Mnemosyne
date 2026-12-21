# Notes: serving-load-smoke-qualifies-granted-load

Supporting evidence for the main skill. This file is generalized and contains
no internal path, hostname, repository name, issue identifier, or personal
identifier.

## Source context

An inference-serving control plane stored a configuration validation record
for each model and cluster. The record was keyed to the configuration recipe.
A model load created desired state and a time-bounded hold, then printed a
service validation warning that named a separate administrator qualification
command. The load did not send an inference request. The supervisor reconciled
desired state on a periodic pass and submitted replicas.

The source change had four goals:

1. Stop binding the record to the raw recipe file text. A comment or formatting
   edit must not rotate the identity.
2. Treat a stale record as a warning or pending state, not a blocking failure.
   An invalid record remains a failure.
3. Make a bounded serving smoke part of the load command the user-facing
   qualification. Do not write a validation record or assert a server-side
   supported state from the client.
4. Keep the smoke from failing a granted load when the wait or probe fails.

## Before and after

| Area | Before | After |
| --------- | --------- | --------- |
| Record identity | Digest of raw recipe file text | Digest of the parsed canonical recipe from one tolerant parse shared by reader and writer |
| Stale state | Mapped to blocking failure | Mapped to pending warning; invalid stays failure |
| Qualification | Separate administrator qualification command | Bounded load smoke sends one request after the grant; an answer is the user-facing qualification |
| Probe errors | One HTTP error family caught; an invalid URL escaped | Every exception caught at the probe boundary; one result line |
| Wait | Waited only while the state was starting | Polls the whole bound while the record is readable through `off`; ends early only for absent, unreadable, stale, or malformed records |
| Script callers | Caller enumeration incomplete | Every scripted caller passes an explicit skip or fitting bound |

## Observed failure shapes

- A comment edit rotated the raw-text identity and marked the record stale. The
  report mapped stale to failure and exited nonzero.
- A strict second parse refused a recipe that a newer release extended. The
  validation reader exited with a usage error instead of emitting its report.
- A cold zero-floor pool emitted `off` with `live=0`, `floor=0`, and
  `pending=0` until the supervisor reconcile pass. The load answer arrived
  before that pass. The wait ended on the first `off` read and the default wait
  bound was never used.
- A malformed URL raised an invalid-URL exception outside the HTTP error
  family. It escaped the probe and ended a granted load with exit 1.
- A non-finite wait value passed parse validation and skipped the wait logic.
- A third scripted caller with its own job time limit was missed when the
  default wait option was added.

## Verification evidence

Focused behavior tests covered:

- a comment-only recipe edit keeps the recipe identity;
- a recipe field edit rotates the identity, and a stale record reports pending
  without blocking the report;
- an extended recipe with an unknown field stays readable;
- a cold-pool wait records the `off -> starting -> serving` sequence;
- a probe exception leaves the granted load result unchanged;
- a non-finite wait value is rejected;
- scripted callers pass an explicit skip or fitting bound.

The focused load and validation test suites passed after the change, and the
changed files passed lint, formatting, and type checks. Verification is source
and focused-test evidence only. No live cluster run was part of the change
session.

## Boundaries and near entries

- `runtime-component-checks-degrade-not-stop` holds the general rule that
  post-launch checks degrade and do not stop a component. This entry applies
  that rule to a client smoke after a granted state change and adds the
  qualification record rules.
- `provenance-absence-warns-when-digest-check-remains` separates optional
  provenance records from required trust evidence. This entry separates a
  configuration validation record from live serving proof.
- `tolerant-reader-cross-version-records` defines strict and tolerant record
  readers. This entry adds the rule that a recipe digest uses the same
  tolerant parse as the reader and writer.
- `cross-host-identity-divergence-volatile-hash-inputs` keeps unrelated record
  changes out of identity. This entry applies that rule to a recipe file whose
  comments and formatting are not recipe fields.
- `fleet-model-smoke-validation` records `off` rows as not-smokable during a
  one-shot sweep with no wait budget. This entry waits through `off` after a
  load grant while the status record is readable.
- `autoscaled-replica-demand-probing` covers demand-driven scale-out where a
  metadata read is not demand. This entry covers a load grant that already
  created desired state and needs no demand probe during the wait.
- `containerized-serving-smoke-verification` covers sealed image pre-gate
  evidence. This entry covers user-facing qualification of a load operation.

## Duplicate and open-change check

Discovery was compared against the local delivery base and the open pull
request list at authoring time. No merged entry and no open change carried the
combined decision in this entry. Open changes touched adjacent entries such as
the zero-capacity pool and replica-floor entries, not this target.
