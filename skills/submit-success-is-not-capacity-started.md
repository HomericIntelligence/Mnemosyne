---
name: submit-success-is-not-capacity-started
description: "Cross-check a successful submit against scheduler-side admission signals before you trust it. Use when: (1) a load, pin, or scale operation returns success but the target pool never starts, (2) a submit result record looks final while no worker job appears in the scheduler queue, (3) a status endpoint reports a pool as available while the serving processes are down, or (4) you must decide whether an accepted request reached the scheduler at all."
category: debugging
date: 2026-12-01
version: "1.0.0"
user-invocable: false
verification: verified-live
tags: [admission, submit-success, scheduler, pending-jobs, capacity, stale-status, diagnostic, control-plane]
---

# Submit Success Is Not Capacity Started

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-01 |
| **Objective** | Decide whether a successful submit actually started capacity, by reading scheduler-side signals that the submit path does not control. |
| **Outcome** | Operational. A load operation returned success with a final result record, but the target pool never started: no worker job was submitted and no queued work appeared. The root cause was an admission stall in the deployment-preparation path, not in the operation that reported success. |
| **Verification** | verified-live: the empty scheduler queue, the unchanged pending-job count, and the deficit rows were read from the live scheduler and control plane during the incident. See [notes](submit-success-is-not-capacity-started.notes.md). |

A success result proves that the operation path accepted the request. It does
not prove that a scheduler job was created, that workers will start, or that
any capacity will exist. Between the accepted request and the running pool
sits an admission step that can stall while the operation still reports
success.

## When to Use

- A load, pin, or scale operation returns success, and the target pool never starts.
- The operation result is a final record, and someone reads that record as proof that capacity started.
- A status endpoint reports a pool as available, but requests to it fail or hang.
- You must decide whether an accepted request reached the scheduler, before you change code or restart components.

## Verified Workflow

### Quick Reference

```text
On success-with-no-capacity, check three signals the submit path does not own:

1. Worker jobs:      did any worker job appear in the scheduler at all?
2. Pending count:    did the scheduler pending-job count move above zero?
3. Sibling capacity: do sibling entries show a deficit with zero queued jobs?

All three empty  -> the request never reached the scheduler: admission stall.
Jobs present     -> the problem is after admission: scheduling, image,
                    or worker startup. Use the scheduler job state next.
```

### Suggested Approach

1. **Treat the success result as one claim, not as proof.** A final result
   record states what the operation path did. It says nothing about the
   scheduler state unless the operation read it in the same transaction.
   Record the result identifier, then look elsewhere.

2. **Read the scheduler before you read any status view.** Count worker jobs
   for the target pool, read the pending-job count, and compare sibling
   capacity entries. The diagnostic signature of an admission stall is all
   three empty at once: zero worker jobs submitted, pending count stayed at
   zero, and sibling entries show a deficit with nothing queued. A request
   that reached the scheduler leaves a job row even when the job cannot start.

3. **Never confirm capacity from a status endpoint alone.** A status endpoint
   can report "available" from a stale status file while the serving pools are
   down. Pair the status read with one signal the status writer does not
   control: a scheduler queue read, a process listing on the target host class,
   or one end-to-end request against the pool.

4. **Split the failure domain before you change anything.** No scheduler rows
   and a success result point at the admission path between the operation and
   the scheduler submission, often a record or schema scoping defect in the
   deployment-preparation lane. Scheduler rows that never start point at
   scheduling constraints, images, or worker startup instead. The two cases
   have different owners and different fixes.

5. **Keep the evidence immutable.** The success record, the empty queue read,
   and the deficit rows are the incident evidence. Collect them before any
   restart, because a restart destroys the admission-stall state.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Trusted the success result | Read the immutable result record of the load operation as proof that the pool started | No worker job was ever submitted, and the pending-job count stayed at zero while the record said success | A success result proves acceptance by the operation path, not admission by the scheduler |
| Trusted the status endpoint | Confirmed "available" from the status view and moved on | The endpoint served a stale status file while the serving pools were down | Pair every status read with one scheduler-side or process-side signal the status writer does not control |
| Looked for a defect in the operation path | Re-investigated the load and pin operation that reported success | The operation path had accepted the request correctly; the stall sat in the admission step between acceptance and scheduler submission | On success-with-no-capacity, investigate the admission seam, not only the path that printed success |

## Results & Parameters

### Configuration

```yaml
admission_crosscheck:
  signals:            # read all three before any verdict
    - worker_jobs_submitted        # scheduler queue for the target pool
    - pending_job_count            # scheduler-side, not control-plane cache
    - sibling_capacity_deficit     # deficit with zero queued jobs
  signature:
    admission_stall: all three empty while the result says success
    after_admission: jobs present but never starting
  status_rule: a status endpoint read is never sufficient on its own
  evidence_rule: collect the record and the queue reads before any restart
```

### Expected Output

- One verdict with a named failure domain: admission stall, or post-admission startup.
- The three signal readings that support the verdict, taken before any restart.
- For an admission stall: the seam between the accepted request and the scheduler submission, with the scoping or record defect that stalled it.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A private model-serving control plane in front of a batch scheduler | A load operation that returned success while the target pool never started | Zero worker jobs, pending count 0, and sibling deficit rows with zero queued jobs isolated the stall to admission; the root cause was record scoping in the deployment-preparation lane. See the [notes](submit-success-is-not-capacity-started.notes.md). |

## References

- [service-down-report-triage](service-down-report-triage.md) — classifies a "down" report before deep diagnosis; this entry owns the success-with-no-capacity cross-check.
- [lease-clock-starts-at-work-start](lease-clock-starts-at-work-start.md) — the registration lifecycle that sits behind the same admission seam.
- [prove-long-running-process-liveness](prove-long-running-process-liveness.md) — proves liveness from outputs before an outage claim; the same do-not-trust-one-signal rule in reverse.
- [scheduled-job-per-host-state-discovery](scheduled-job-per-host-state-discovery.md) — reading per-host scheduler state without a service account.
