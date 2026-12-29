---
name: slurm-unitless-mem-request-oom-kills
license: BSD-3-Clause
description: "Find why a process inside a running Slurm allocation keeps getting OOM-killed, and fix the memory request. Use when: (1) an interactive or long-running process inside an allocation is killed repeatedly with SIGKILL, exit code 137, or OUT_OF_MEMORY, (2) the allocation shows RUNNING and the node has free memory, (3) a wrapper tool derives the memory request from the CPU count or a bare number and passes it to sbatch --mem, or (4) sacct shows a small ReqMem that scales exactly with the CPU count."
category: debugging
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - slurm
  - sacct
  - mem
  - oom
  - memory-request
  - unit-suffix
  - sbatch
  - tmux
  - allocation
  - exit-137
---

# A Unitless Slurm Memory Request Means Megabytes and OOM-Kills the Workload

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Identify why processes inside a running scheduler allocation keep getting killed, and fix the memory request. |
| **Outcome** | Successful locally. sacct showed ReqMem of 48M and 64M on 24-CPU and 32-CPU jobs. The job logs recorded oom_kill events. A resubmission with an explicit G suffix ran the workload to completion. |

## When to Use

- A process inside an allocation keeps getting killed with SIGKILL, exit code 137, or OUT_OF_MEMORY, but the allocation state is RUNNING and the node reports free memory.
- The allocation holds a long-lived session, such as a tmux session kept alive by a batch job, and an interactive tool, such as an agent CLI, dies inside it on start or early in its run.
- A wrapper tool or script computes the memory request from the CPU count, or from a number the user typed, and passes that value to `sbatch --mem` without a unit suffix.
- You must choose between a too-small job memory request, a step-level cgroup limit, and an external killer.

## Core Rule

Slurm reads a bare number in `--mem` as mebibytes; the suffix `[K|M|G|T]` selects another unit. `--mem 64` requests 64 MB, not 64 GB. A request that scales exactly with the CPU count, such as 48M on 24 CPUs and 64M on 32 CPUs, is the signature of a wrapper that multiplied a per-CPU number and passed it without a unit. The allocation then holds a cgroup limit that any normal process exceeds at startup, so the memory-cgroup OOM killer ends the process.

## Verified Workflow

### Quick Reference

```bash
# 1. Compare the requested memory with the workload need.
sacct -j <jobid> -o JobID,ReqMem,MaxRSS,State,ExitCode
# A tiny ReqMem, such as 64M, and a killed step with OUT_OF_MEMORY point at the request.

# 2. Confirm the kill was a cgroup OOM event.
grep -i oom <job-output-file>
# "Detected N oom_kill events in StepId=<jobid>.batch. Some of the step tasks have been OOM Killed."

# 3. Resubmit with an explicit unit suffix.
sbatch --cpus-per-task <n> --mem 8G ...         # correct
sbatch --cpus-per-task <n> --mem $((n * 2))     # wrong: a bare number means mebibytes
sbatch --cpus-per-task <n> --mem $((n * 2))G    # correct when you scale by CPU count

# 4. Measure before you size.
/usr/bin/time -v <command>
# "Maximum resident set size (kbytes): N"
```

### Suggested Approach

1. Check the job memory request before you debug the workload. A process that is killed inside a RUNNING allocation usually means the limit ended it, not the code.
2. Run the sacct query and read ReqMem. If ReqMem is very small, in the tens of megabytes, or scales exactly with the CPU count, the request itself is the fault.
3. Check the job output for `oom_kill events`. This separates a cgroup OOM kill from an external killer and from a walltime expiry.
4. If ReqMem is large but a step still dies, use a different entry: the step cgroup limit does not inherit the job request. See [Slurm step memory does not inherit job mem](slurm-step-memory-does-not-inherit-job-mem.md).
5. Resubmit with an explicit suffix. Restarting the process inside the same allocation does not help, because the cgroup limit does not change.
6. Size the request from a measurement, not from the CPU count. In the verified case, a basic interactive agent CLI run used about 300 MB. A wrapper default, such as 8G, is usually enough.
7. If the wrapper already has a safe default, do not override it with a bare number. Pass the unit suffix explicitly, or keep the default.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Resubmit the allocation with a memory number derived from the CPU count, such as `--mem 48` for 24 CPUs and `--mem 64` for 32 CPUs. | The numbers were meant as gigabytes. | Slurm read them as mebibytes, so each allocation held only tens of megabytes. | A bare `--mem` number is mebibytes. Always write the unit. |
| Restart the killed process inside the still-running allocation. | Started the same process again after each kill. | The cgroup limit did not change, so the process was OOM-killed again at startup. | Fix the request itself by resubmitting. Do not retry inside a limit that is too small. |
| Blame the workload before checking the request. | Investigated the process behavior without checking the allocation first. | The allocation held only 48-64 MB, so any normal process exceeded the limit at startup. | Check sacct ReqMem first. A RUNNING allocation with a tiny ReqMem and oom_kill log lines points at the request, not the code. |

## Results & Parameters

### Configuration

```text
Rule: every --mem value carries a unit suffix (K, M, G, T).
Scaling by CPU count: --mem $((cpus * 2))G, never --mem $((cpus * 2)).
Sanity check: a normal workload requests thousands of megabytes per CPU,
not single-digit or double-digit megabytes.
```

### Expected Output

- `sacct` shows ReqMem with the intended unit, for example `8G`.
- In a killed run, the killed step shows MaxRSS at or near the small limit, for example 27-33 MB. This confirms the limit, not the workload, ended the process.
- After a resubmission with an explicit suffix, the process runs to completion and the job log has no `oom_kill` lines.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Shared Slurm GPU cluster | A wrapper tool held a tmux session inside a batch allocation. An interactive agent CLI kept getting killed inside it. | sacct showed ReqMem of 48M on a 24-CPU job and 64M on a 32-CPU job. The job logs recorded oom_kill events. A control job with `--mem 16G` ran the CLI to completion at about 300 MB MaxRSS. See [notes](slurm-unitless-mem-request-oom-kills.notes.md). |

## References

- [Slurm step memory does not inherit job mem](slurm-step-memory-does-not-inherit-job-mem.md): a large job request with a killed step is a different failure mode.
- [Cgroup memory limit mimics an infinite-loop hang](cgroup-memory-limit-mimics-infinite-loop-hang.md): a memory limit that causes a hang, not a kill.
- [Slurm memcg OOM kills a cross-filesystem copy](slurm-memcg-oom-kills-cross-filesystem-copy.md): SIGKILL attribution to a memory cgroup during a transfer.
- Slurm `sbatch` manual page, `--mem` option: memory is specified per node, the default unit is mebibytes, and the suffix `[K|M|G|T]` selects another unit.
