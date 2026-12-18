# Notes: Control-Plane Allocation Move Inventory

Supporting evidence for [control-plane-allocation-move-inventory](control-plane-allocation-move-inventory.md).
Project, host, repository, job, and issue identifiers are omitted.

## Cold cutover that cancels the job hosting the operator (added 2026-12-18)

- Trigger: a release cutover stopped the gateway allocation and submitted a new
  gateway job. The operator ran as a step inside that lane job.
- Failure shape: later cold-cutover resume attempts stopped the lane job. The
  stop canceled the operator with the job. The published gateway record was
  absent and the gateway health check did not answer.
- Diagnostic: the release ledger warned that the operator was a step of the lane
  job and that the cold stop would cancel it. Repeated resume attempts reported
  the operator dead and a stale endpoint record. Connection refused prevented
  activation, gateway start, and pool restore.
- Recovery: start the operator as a standing host job outside the job set that
  the cutover cancels. Confirm a live operator answer. Resume the cutover; the
  new gateway job starts and publishes the discovery record.
- Evidence limit: one production recovery on one cluster. The generalized rule
  is that a control process must not run in a failure domain that its own
  operation stops.
