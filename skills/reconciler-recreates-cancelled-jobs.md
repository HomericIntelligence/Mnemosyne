---
name: reconciler-recreates-cancelled-jobs
description: "Stop and remove a service that a controller re-creates after you cancel it. Use when a cancelled scheduler job comes back, when you decommission a service that a reconciler, supervisor, or autoscaler manages, or when you expect a repository configuration removal to stop a running service."
category: debugging
date: 2026-12-23
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - reconciler
  - desired-state
  - decommission
  - scheduler
  - cancel
  - purge
  - live-state
---

# Reconciler Re-Creates Cancelled Jobs: Retire the Live State First

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-23 |
| **Objective** | Remove an unwanted service that a controller manages, so that it does not come back. |
| **Outcome** | Operational. Retiring the live state before the cancel stopped the re-creation. |
| **Verification** | verified-local: one operational session; no automated test. |

A job is an output of the desired state. When a controller still finds the
service eligible, a cancel only makes a gap that the controller fills again.

## When to Use

- A job that you cancel comes back minutes later.
- You must remove a service that a reconciler, supervisor, or autoscaler keeps alive.
- You plan to remove the service from repository configuration and expect this to stop it.
- A purge verb refuses because the desired count is above zero or a job still exists.

## Verified Workflow

### Quick Reference

```text
1. Read the LIVE state that makes the service eligible. Do not read only the repository.
2. Retire its registration or configuration record in live state.
3. Set the desired count to zero. Read it back.
4. Cancel the job. Confirm that no new job appears.
5. Purge the records: dry run first, then apply.
```

### Suggested Approach

1. Treat the first returning job as proof of live eligibility. Do not cancel
   again as a fix.
2. Find each source of eligibility that the running controller reads. Check
   these three:
   - a persisted desired count above zero;
   - a hold with a time limit;
   - a runtime registration record.
3. Do not rely on a repository change. A removal from repository configuration
   does not clear persisted live state. Make the repository change too, but do
   not count it as the stop.
4. Retire the registration or configuration in live state through the supported
   verb. Then set the desired count to zero and confirm it with a read.
5. Cancel only the jobs that you attributed to this service. Then wait for at
   least one reconcile interval and confirm that no new job appears.
6. Run the purge as a dry run first, and read what it will delete. A purge that
   refuses because the desired count is above zero, or because a job exists,
   shows that an earlier step is not complete. Complete that step. Do not delete
   records by hand to get past the refusal.
7. Keep artifacts that retained services share. Check the other users of each
   artifact before you delete it.

If no supported verb can retire a source of eligibility, report that gap to the
owner of the controller. Continue the steps that do not depend on it.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Cancel the job | Cancelled the scheduler jobs of two unwanted services | The jobs came back minutes after each cancel | Change the desired state before you cancel its output |
| Repository removal as the stop | Examined a removal of the services from repository configuration | Persisted live state still made the services eligible, so this removal alone would not stop them | Retire the live records; the repository change only keeps the intent consistent |

## Results & Parameters

### Configuration

```yaml
remove_order:
  - retire_live_registration_or_config
  - set_desired_zero_and_read_back
  - cancel_attributed_job
  - confirm_no_new_job_for_one_reconcile_interval
  - purge_dry_run
  - purge_apply
keep: artifacts_that_retained_services_share
```

### Expected Output

- The desired count reads zero and no hold or registration makes the service eligible.
- No new job appears after one reconcile interval.
- The purge dry run lists only the records of the removed service.
- Retained services still find their shared artifacts.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A shared-cluster serving deployment | Removal of two unwanted services that a controller re-created after each cancel | One operational session. |

## References

- [identify-before-cancelling-scheduler-steps](identify-before-cancelling-scheduler-steps.md): attribute a job or step to its owner before you cancel it.
- [live-hotfix-content-addressed-identity-rotation](live-hotfix-content-addressed-identity-rotation.md): a job can also come back because the scheduler requeues it; disable requeue before the cancel.
- [state-enforced-reconcile](state-enforced-reconcile.md): design a controller so that each reconcile path obeys a parked state.
- [stale-deployment-record-retirement](stale-deployment-record-retirement.md): retire stale records that no running job uses.
