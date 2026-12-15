---
name: slurm-requeue-loop-escape
license: BSD-3-Clause
description: "Detect and exit a Slurm preemption-requeue loop that cannot reach a terminal state, and move the job to a non-preempting placement. Use when: (1) a long job on a preemptible partition returns to PENDING after every preemption and its Restarts or Requeue counts grow, (2) each attempt restarts the payload from the beginning with no checkpoint or resume, (3) the observed contiguous runtime window is shorter than the payload needs, (4) a watcher or monitor keyed on the job leaving the queue or reaching a terminal state never fires, or (5) a command-line sbatch option must override a partition directive in the batch script."
category: tooling
date: "2026-12-15"
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [slurm, sbatch, partition, preemption, requeue, starvation, watcher, escalation, partition-override, liveness]
---

# Slurm Requeue Loop Escape

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-15 |
| **Objective** | Stop an unbounded preemption-requeue loop, recover the stalled wait, and get the payload a placement where it can finish. |
| **Outcome** | Successful. A job that had restarted 14 times without a completed attempt completed in 2 h 49 min on a non-preempting partition after one command-line partition override. |
| **Verification** | verified-local on a shared Slurm cluster with `PreemptMode=REQUEUE` and a low-priority partition behind long-running production work. |

## When to Use

- A job of yours returns to `PENDING` after each preemption. `scontrol show job` shows `Requeue=1`, a growing `Restarts` count, and repeated `CANCELLED ... DUE TO PREEMPTION` lines in the job log.
- Each attempt restarts the payload from the first phase; there is no checkpoint, resume, or reuse of completed work.
- The largest contiguous runtime window you observe is shorter than the payload needs, so no attempt can finish.
- A watcher or monitor fires only when the job leaves the queue or reaches a terminal state. A requeued job stays in the queue, so the wait never finishes and the owning agent stays asleep.
- You must move the job to a partition that does not preempt it without editing the batch script.

Do not use this entry to find which job preempted yours. Use [slurm-requeue-preemptor-attribution](slurm-requeue-preemptor-attribution.md) for that.

## Verified Workflow

### Quick Reference

```bash
# 1. Confirm the requeue loop from the scheduler and the job log.
scontrol show job <id> | grep -E 'JobState|Partition|Requeue|Restarts|Reason|TimeLimit'
sacct -j <id> -n -o JobID,State,Start,End,Elapsed,ExitCode   # one current-state row; PENDING while requeued
grep -m3 'DUE TO PREEMPTION' <job-log>                       # each restart is a fresh preemption

# 2. Compare the needed contiguous runtime with the observed windows.
#    Needed = model load + setup + every phase or cell.
#    Window = elapsed run time between each PENDING return and the next preemption.

# 3. Verify that the target placement accepts the account and partition.
sacctmgr show assoc where user="$USER" format=account,partition,qos -nP
scontrol show partition <target-partition> | grep -E 'AllowAccounts|AllowQos|PriorityTier'

# 4. Prove the command-line override on a throwaway job before the real submission.
printf '#!/bin/bash\n#SBATCH --partition=<preemptible-partition>\n#SBATCH --time=2\n#SBATCH --cpus-per-task=1\nsleep 60\n' > /tmp/probe.sbatch
jid=$(sbatch --parsable --partition=<target-partition> /tmp/probe.sbatch)
scontrol show job "$jid" | grep -E 'JobState|Partition|Account'   # Partition must show <target-partition>
scancel "$jid"

# 5. Move the job: submit and verify the replacement, then cancel the old job and retire its watcher.
newid=$(sbatch --parsable --requeue --partition=<target-partition> <other original options> script.sbatch)
scontrol show job "$newid" | grep -E 'JobState|Partition|Account|Reason'
scancel <old-id>
# arm monitoring on "$newid"; stop the watcher that was bound to <old-id>
```

### Suggested Approach

1. **Classify the loop before you wait.** Read `scontrol show job` and the job log. `Requeue=1`, a growing `Restarts` count, repeated `CANCELLED ... DUE TO PREEMPTION` lines, and per-attempt directories that restart at the first phase all show a requeue loop with no progress between attempts. `sacct -j <id>` returns one row for a requeued job and that row shows the current state (often `PENDING`); do not wait for a terminal `FAILED` or `COMPLETED` row that a requeued job never reaches.
2. **Prove that the loop cannot converge.** Measure the contiguous runtime that each attempt receives and compare it with the minimum runtime the payload needs (load, setup, and every phase). If one phase or cell needs more time than the largest observed window, the loop has no completion path. Record the attempt count, the window lengths, and the needed runtime.
3. **Find the waiting gap.** A job with `--requeue` stays in the queue when it is preempted and resubmitted. A watcher that fires when the job leaves the queue never fires, and a monitor that skips queued jobs stays silent. The owning agent waits without a wake-up. Report this gap; it is not a normal wait.
4. **Get the job a placement where it can finish.** When the owner permits a placement change, move the job to a partition that does not preempt it, under the same account. When the placement, account, priority, or measurement scope needs an owner decision, escalate with the evidence from steps 1 and 2 and list the choices: a new partition or account, a dedicated or off-peak window, a reduced scope, or partial results.
5. **Verify the override before the real submission.** `sbatch --partition=<target>` on the command line overrides `#SBATCH --partition=<old>` in the batch script. Confirm it with a minimal throwaway job that has the old directive and the new command-line partition. Read `scontrol show job` to confirm `Partition=<target>`, then cancel the probe. Do not assume that the override works; verify it.
6. **Move the job without a gap or a duplicate.** Submit the replacement with the same account and input options, and verify its `Partition` and state with `scontrol show job`. Then cancel the old job, stop the watcher bound to the old job ID, and arm monitoring on the new ID. A watcher bound to the old ID can report the cancellation as a completion. Check the queue for duplicates before you add a job.
7. **Escalate when waiting is the only remaining choice.** Give the owner the attempt count, the observed windows, the needed runtime, the job specification, and the waiting gap. Do not leave a silent wait as the plan.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | ------------- |
| Wait for the job to finish on the preemptible partition | Kept a watcher that waited for the job to leave the queue | `--requeue` returned the job to `PENDING` after every preemption; it never left the queue, the watcher never fired, and the agent waited for hours | A wait keyed on queue exit cannot complete while `--requeue` holds the job in the queue; detect the requeue loop from scheduler and log evidence |
| Count restarts as progress | Treated the growing attempt counter as forward progress | Every attempt re-ran setup and restarted at the first phase; no attempt reached the end | Without checkpoint or resume, only a completed attempt is progress; measure whether attempt N starts at phase 1 |
| Wait for a terminal accounting row | Waited for a `FAILED`, `TIMEOUT`, or `COMPLETED` row to trigger recovery | `sacct` returns one current-state row for a requeued job; while requeued it shows `PENDING` | Act on `scontrol` state and the job log; do not wait for a terminal row that never arrives |
| Edit the script to change the partition | Assumed that the batch script had to be edited | The command-line `--partition` overrides the `#SBATCH` directive; the probe confirmed the target partition | Verify the command-line override with a throwaway job and `scontrol show job` before resubmitting the real payload |
| Cancel before the replacement is confirmed | Planned to cancel the old job, then submit the replacement | A gap or a failed submit leaves no job and an unclear state | Submit and verify the replacement first, then cancel the old job |

## Results & Parameters

### Configuration

```yaml
requeue_loop_signals:
  scontrol_fields: [JobState, Partition, Requeue, Restarts, Reason, TimeLimit]
  job_log_marker: "CANCELLED ... DUE TO PREEMPTION"
  attempt_layout: one directory per restart, each starting at the first phase
  sacct_behavior: one current-state row; PENDING while requeued
wait_gap:
  requeued_job_stays_in_queue: true
  watchers_that_never_fire: [job-leaves-queue, terminal-state-only, monitor-that-skips-queued-jobs]
convergence_test: largest observed contiguous window < payload minimum runtime -> escalate
override_check:
  submit_form: sbatch --partition=<target> script.sbatch
  probe: throwaway job with #SBATCH --partition=<old>; confirm Partition=<target> with scontrol show job; cancel
move_sequence: submit -> verify Partition and state -> cancel old job -> stop old watcher -> watch new job id
duplicate_guard: list matching jobs before submit
```

### Expected Output

- `scontrol show job <new-id>` shows `Partition=<target>` and a normal state.
- The replacement runs without preemption and completes its phases; the old job shows `CANCELLED`.
- Monitoring is bound to the new job ID; the loop evidence and any escalation are recorded.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Shared Slurm cluster (tooling) | Low-priority preemptible partition behind long-running production jobs | A job that needed about 2 to 3 hours of contiguous time was preempted after 9 to 14 minutes on each requeue and restarted from the start 14 times. Its watcher never fired because `--requeue` kept the job in the queue. A command-line partition override moved it to a non-preempting partition, where it completed in 2 h 49 min with exit code 0. Identifiers are withheld; see [notes](slurm-requeue-loop-escape.notes.md). |

## References

- [Slurm Requeue: Attribute the Preemptor from Timing, Not from Config](slurm-requeue-preemptor-attribution.md)
- [Slurm Multi-Account Capacity Evaluation](slurm-multi-account-capacity-evaluation.md)
- [Slurm Account and Partition Discovery](slurm-account-partition-discovery.md)
- [Slurm Scheduled Serving Benchmark Sweeps](slurm-scheduled-serving-benchmark-sweeps.md)
- [Slurm Queued srun Timeout False Failure](slurm-queued-srun-timeout-false-failure.md)
