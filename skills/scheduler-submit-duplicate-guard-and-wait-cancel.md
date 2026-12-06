---
name: scheduler-submit-duplicate-guard-and-wait-cancel
description: "Stop a submitter from stacking duplicate queued batch jobs. Use when many identical jobs wait in a scheduler queue for one logical task, a submit command is fire-and-forget, or a worker runs a blocking submit-and-wait client that can die while its job is still queued."
category: tooling
date: 2026-11-28
version: "1.0.0"
user-invocable: false
tags:
  - slurm
  - sbatch
  - scancel
  - duplicate-submission
  - orphaned-job
  - queue
  - idempotency
  - sbatch-wait
---

# Guard Job Submission Against Queued Duplicates and Orphans

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-28 |
| **Objective** | Keep one live scheduler job for one logical task, even when the first job waits in the queue. |
| **Outcome** | Operational as a diagnosis rule. Source inspection found the cause. No runtime repro was done. |

## When to Use

- The queue shows many pending jobs with the same name and one reason such as a priority wait.
- A submit command returns after it gets a job ID, and it does not look at existing jobs.
- A worker submits with a blocking wait (`sbatch --wait`) and has a client timeout, a restart, or its own time limit.
- A job script has a "target already exists" check, and you expect that check to stop duplicates.

## Verified Workflow

### Quick Reference

```bash
# Find duplicates: same name, still pending, one logical task
squeue -u "$USER" -h -o "%i %j %t %r" | sort -k2

# Before you submit: look for an active job of the same logical identity
squeue -u "$USER" -h -t PENDING,RUNNING,CONFIGURING -n "<job-name>" -o "%i"
```

### Suggested Approach

1. Find every code path that submits the job. Use the job-name template to find them. Expect more than one path (a CLI command and a worker).
2. For each path, decide when its duplicate check can run. A check inside the job script runs only when the job starts. A job that waits in the queue has not started, so that check cannot stop the next submit.
3. Put a submit-time guard in each submitter. Query the queue for an active job with the same logical identity (name plus target). Reuse that job ID or refuse. Make the logical identity part of the job name, or use a comment field, so that the query can match it.
4. For a blocking wait client, find out what happens when the client dies. Killing the wait client does not cancel the job. If the client times out or the worker stops, the job stays queued and the next request creates another one. Cancel the job in the failure path (`scancel <jobid>`). The job ID is only available with `--parsable` and without `--wait`, so submit first, then poll the state, or read the ID from the client output before the long wait.
5. A request-ID claim (one claim per request) does not de-duplicate by task. A new request for the same task gets a new ID. Put the task-level check in the submitter.
6. Clean up existing duplicates by hand only after you confirm which one is the live request. Cancel the others by job ID.

If the queue query is not available, log the condition and still submit. A missing guard must not stop a request that is valid.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| In-script exists check | Rely on the job script to exit when the target already exists. | The script runs only after the scheduler starts the job. Queued jobs never reach it. | A check that must stop duplicates runs at submit time. |
| Per-request claim | Rely on an atomic claim file per request ID. | Each new request has a new ID, so the claim does not group requests by task. | A claim stops one request from running twice. It does not stop two requests for one task. |
| Wait client as owner | Treat the blocking `--wait` client as the owner of the job. | The client can die while the job lives on in the queue. | Cancel the job in the abandon path, or the job becomes an orphan. |

## Results & Parameters

### Configuration

```text
Guard states to treat as active: PENDING, CONFIGURING, RUNNING
Match key: job name that contains the logical task identity
Abandon path: scancel <jobid> before the worker gives up
```

### Expected Output

- One live job for each logical task.
- A second submit for the same task prints the existing job ID, or refuses with a clear message.
- A worker that gives up leaves no queued job behind it.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private cluster tooling | Source reading of a staging submitter and a pull worker while diagnosing eight identical pending jobs. | No runtime repro. The fix was proposed and not yet applied. |

## References

- [reconcile-before-retry-mutation-status-loss](reconcile-before-retry-mutation-status-loss.md)
- [slurm-job-content-attribution](slurm-job-content-attribution.md)
