# Notes: Validate a Cold Cutover Beyond Serving Health

Supporting evidence for [validate-cold-cutover-lifecycle-state](validate-cold-cutover-lifecycle-state.md).
Project, host, repository, job, and issue identifiers are omitted.

## Production cold restart validation, 2026-12-18

- The operation was a cold restart of an existing deployment. It preserved the
  release record, database, credentials, and published client, and removed
  runtime state before the start. It was not a first install.
- The request path passed: the health route returned HTTP 200, two bounded
  authenticated requests returned a correct reply, and the deployed release,
  manifest, source revision, client, and documentation agreed.
- The active authority reported follower mode with a waiting-for-handover
  result. No writer record existed. The serving process held a loaded
  last-good snapshot, so existing requests passed while new key and revocation
  changes waited for the explicit handover.
- One declared floor workload had zero registered replicas while its
  control-process allocation was running and held the required accelerators.
  Its start log stopped during model loading, resource use showed no compute,
  and no registration appeared. This is a floor breach, not a serving pass.
- The previous generation had no stop event in the cutover record, but the
  scheduler showed that its job had ended before the replacement started. The
  correct finding was an evidence gap, not live overlap.
- A read-only release verification passed its identity and runtime checks with
  warnings. The warnings did not fail the command and did not show the two
  unmet lifecycle postconditions.
- A second cutover was not run. The unmet postconditions required an explicit
  handover, diagnosis of the incomplete floor start, and a repeat of only the
  failed checks.

## Boundary

The evidence comes from one live deployment. The general rule is limited to
checks that separate service availability from ownership, registration, and
stop evidence. Root-cause diagnosis for a stalled workload is owned by
[serving-pool-replica-outage-diagnosis](serving-pool-replica-outage-diagnosis.md).
