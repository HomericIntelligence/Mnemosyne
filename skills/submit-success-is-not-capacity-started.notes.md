# Notes: submit-success-is-not-capacity-started

Supporting evidence for the main entry. Generalized: product, host, cluster,
and account identifiers are removed.

## Source session

- One live incident on a model-serving control plane that submits worker jobs
  to a batch scheduler.
- The operation under test was a load (pin) operation for one target pool.

## Observed signature

- The operation returned success. The result record was immutable and looked
  final, so downstream tooling treated it as proof of completion.
- The scheduler held zero worker jobs for the target pool: nothing was ever
  submitted.
- The scheduler-side pending-job count stayed at 0 for the whole window.
- Sibling capacity entries for the same class showed a deficit with zero
  queued jobs, which removed "the queue is full" as an explanation.
- While the pool was down, a status endpoint still reported the pool as
  "available". The endpoint read a status file that no longer reflected the
  serving state.

## Root cause

- The stall sat in the admission step between the accepted request and the
  scheduler submission, in the deployment-preparation lane. The defect was
  record and schema scoping in that lane, not the load operation itself.
- The operation path was correct: it accepted the request and returned its
  record as designed. This is why a code review of the operation alone found
  nothing.

## Diagnostic value of the three-signal crosscheck

- Any one signal can mislead on its own: the success record misleads when
  admission stalls, and the status endpoint misleads when its status file is
  stale.
- The combination is decisive: all three empty at once (no worker jobs,
  pending count 0, sibling deficit with nothing queued) is only consistent
  with a request that never reached the scheduler.
- A request that reaches the scheduler always leaves a job row, even when the
  job can never start, so "no rows at all" separates admission stalls from
  post-admission startup failures.
