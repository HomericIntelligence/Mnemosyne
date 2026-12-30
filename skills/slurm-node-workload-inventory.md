---
name: slurm-node-workload-inventory
license: BSD-3-Clause
description: "Report what runs on a named Slurm node and how its resources are used from scheduler metadata, even when SSH and foreign job logs are denied. Use when: (1) a request names a node and asks what is running on it, (2) you must summarize node CPU, memory, or accelerator occupancy without a node shell, (3) jobs on the node belong to other accounts, or (4) a node state or allocation total disagrees with the rows in the queue."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - slurm
  - squeue
  - scontrol
  - sinfo
  - sacct
  - sstat
  - node-inventory
  - node-state
  - allocation
  - shared-node
  - foreign-jobs
---

# Slurm Node Workload Inventory

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Answer what runs on a named Slurm node with live jobs, recent jobs, resource allocation, and stated evidence limits, without a node shell or foreign logs. |
| **Outcome** | Operational. Scheduler metadata alone identified every live job, its resource request and elapsed time, the node allocation totals, and the recent job history. SSH, `sstat`, and owner-only logs were denied, and the report stated those limits. |
| **Verification** | verified-local on a shared Slurm cluster with foreign-owned jobs and owner-only job logs. |

## When to Use

- A request names a node and asks what is running on it, or asks for the live workload or utilization of the node.
- You have no SSH access to the compute node, or `ssh <node>` fails with `Permission denied (publickey)`.
- You must summarize accelerator, CPU, or memory occupancy from scheduler data alone.
- Jobs on the node belong to other accounts, and their log directories are not readable.
- A node state includes `COMPLETING`, or an allocation total disagrees with a sum of queue rows.

Do not use this entry for these intents:

- Identify what one job executes, including wrapper scripts, payloads, and per-process attribution: see `slurm-job-content-attribution`.
- Classify a terminal foreign job or gate an artifact on a job result: see `slurm-foreign-job-artifact-gate`.
- Map jobs to accounts, partitions, or QOS entries: see `slurm-account-partition-discovery`.

## Verified Workflow

### Quick Reference

```bash
# 1. Node summary: state, CPU counts, memory, GRES, partitions.
sinfo -n <node> -N -o "%N %P %t %C %m %G %e"
scontrol show node <node>

# 2. Live jobs on the node (includes completing CG rows).
squeue -w <node> -o "%.10i %.30j %.10u %.2t %.12M %.6D %b %C %m"

# 3. Per-job identity and request bundle (works for foreign jobs).
for j in $(squeue -w <node> -h -o "%i"); do
  scontrol show job "$j" -o
done

# 4. Recent history on the node (allocating jobs only).
sacct -N <node> -S <start-time> -o JobID,JobName%32,User,State,Elapsed,AllocTRES%60 -X

# 5. Read only paths that are readable to your identity.
ls -l <stdout-path> <stderr-path> <workdir>
tail -n 20 <stdout-path>
```

### Suggested Approach

1. **Get the node facts first.** Use `sinfo -n <node> -N` and `scontrol show node <node>`. `sinfo -N` prints one row for each partition that contains the node. Do not add these rows. Read `CPUTot`, `CPUAlloc`, `RealMemory`, `AllocMem`, `FreeMem`, `CPULoad`, `Gres`, and `AllocTRES` from one `scontrol show node` record.
2. **List the live queue rows.** `squeue -w <node>` lists jobs from all partitions. Keep the state column. A `CG` (completing) row still appears in the queue and sets the `COMPLETING` flag on the node state.
3. **Read per-job metadata for each queue row.** Use `scontrol show job <id>`. For a compact report, keep `JobName`, `UserId`, `Command`, `WorkDir`, `StdOut`, `StdErr`, `NodeList`, `NumCPUs`, `TRES`, `RunTime`, `TimeLimit`, `StartTime`, and `EndTime`. For a foreign job, this metadata is readable and gives the owner, requested CPU, memory, GRES, elapsed time, time limit, and submit path. Do not try `srun --overlap --jobid=<foreign-id>` or `sstat`; step access requires ownership.
4. **Reconcile queue rows with node allocation counters.** Sum the requests of rows that still count in `AllocTRES` and `AllocMem`. A `CG` row does not count in `AllocTRES` or `AllocMem`. Do not add `CG` rows to the allocated total. Compare your sum with `AllocTRES` and `AllocMem` to find a mismatch.
5. **Check recent history.** Use `sacct -N <node> -S <start-time> -X` to see jobs that ended recently and jobs that are still in progress. `-X` keeps job allocations and excludes step rows. Short-lived jobs explain high recent churn when the live queue is small.
6. **Gate log evidence before you cite it.** Test each `StdOut`, `StdErr`, and `WorkDir` path with `ls -l`. Logs on a shared filesystem can be readable for a foreign job, or blocked by `0700` or `0750` parent directories. A readable tail can show live progress or an idle loop. If the path is denied, report the metadata-only conclusion and the access limit.
7. **Explain resource shape, not only job count.** State how many accelerators or other GPUs are allocated, which job holds them, and the time limit of a long-lived holder. One job can hold all GPUs for weeks while the CPUs and memory of the node serve other work.
8. **Report per job:** owner, resource request, elapsed time and time limit, state, command, workdir, log readability, and the evidence level. List the denied probes that set limits, such as SSH, `sstat`, and owner-only logs. Do not infer GPU utilization or process-level detail when those probes fail.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | `sstat -j <foreign-job-ids> --allsteps` for live memory and CPU use. | `slurm_job_step_stat: ... Invalid user id` for every step, including `.extern` and `.batch`. | Step statistics need job ownership, like `srun --overlap`. Use `scontrol show node` and `scontrol show job` for foreign jobs. |
| Attempt 2 | `ssh <node> hostname` and the GPU monitor command to read GPU use and local processes. | `Permission denied (publickey)`. Compute nodes do not accept the login identity. | Use scheduler counters (`AllocTRES`, `AllocMem`, `CPULoad`, `Gres`) and queue metadata. Report the SSH limit and do not claim GPU utilization. |
| Attempt 3 | `tail` the `StdOut`/`StdErr` log of foreign-owned jobs and its parent directory. | `Permission denied`; the log directory is owner-only (`0700`). | Gate every log path with `ls -l` first. Use a metadata-only summary when the path is denied. |

## Results & Parameters

### Configuration

Node record format:

```bash
scontrol show node <node> | tr ' ' '\n' | grep -E '^(NodeName|State|CPUAlloc|CPUEfctv|CPUTot|RealMemory|AllocMem|FreeMem|CPULoad|Gres|AllocTRES|Partitions)='
```

Live job format:

```bash
squeue -w <node> -o "%.10i %.30j %.10u %.2t %.12M %.6D %b %C %m"
```

### Expected Output

- Node record: state, total and allocated CPUs, total and allocated memory, free memory, load average, GRES, and `AllocTRES`.
- Per live job: job ID, name, owner, state, elapsed time, time limit, CPUs, memory, GRES, and command.
- Sum of counted job requests that agrees with `AllocTRES` and `AllocMem`; completing rows are named separately.
- Recent job history from `sacct -N`, grouped by outcome.
- For each job: evidence source (scheduler metadata or readable log tail) and each limit (SSH, `sstat`, owner-only log).

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Shared Slurm cluster | Node-scoped live and recent workload inventory with foreign-owned jobs | See [notes](slurm-node-workload-inventory.notes.md). |

## References

- [Slurm Running-Job Content Attribution](slurm-job-content-attribution.md)
- [Slurm Foreign-Job Observer and Produced-Artifact Pin Gate](slurm-foreign-job-artifact-gate.md)
- [Slurm Account and Partition Discovery](slurm-account-partition-discovery.md)
