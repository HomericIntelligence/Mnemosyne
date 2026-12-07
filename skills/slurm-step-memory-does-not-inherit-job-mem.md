---
name: slurm-step-memory-does-not-inherit-job-mem
license: BSD-3-Clause
description: "Diagnose and fix an srun step that the kernel OOM-kills inside a Slurm allocation with a large memory request. Use when: (1) the job sets --mem=0 or a large --mem and the step still dies, (2) step processes receive SIGKILL, report exit 137, or the step shows OUT_OF_MEMORY while the node reports much free memory, (3) the step allocates a large pinned host pool, such as CUDA pinned memory or a host cache for KV blocks, (4) memory.events inside the step shows oom_kill increments, or (5) sacct MaxRSS is far below the job memory request."
category: debugging
date: 2026-12-07
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - slurm
  - srun
  - step
  - cgroup
  - memory
  - oom
  - oom-kill
  - mem-request
  - pinned-memory
  - cuda-host-alloc
---

# A Slurm srun Step Does Not Inherit the Job Memory Request

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-07 |
| **Objective** | Explain why an srun step is OOM-killed inside an allocation that requests all node memory, and apply the one-line fix. |
| **Outcome** | Successful locally. The step cgroup limit came from a per-CPU default, not from the job request. An explicit `--mem=0` on the `srun` command line fixed the kill, and a probe job verified the limit before and after. |

## When to Use

- A batch job sets `#SBATCH --mem=0` or a large `--mem` value, and one step still receives OOM kills.
- Step processes or ranks receive SIGKILL, report exit code 137, or the step state becomes `OUT_OF_MEMORY` while `free -k` on the node shows most memory free.
- The step allocates a large pinned host pool: CUDA pinned memory from `cudaHostAlloc`/`cuMemHostAlloc`, a host cache for KV blocks, or a similar host-side buffer.
- `/sys/fs/cgroup/memory.events` inside the step shows a nonzero `oom_kill` count, or `memory.max` is much smaller than the node memory.
- `sacct` shows `ReqMem` at roughly the full node and `MaxRSS` far below it at the moment of the kill.
- You must choose between a real node memory shortage, a step cgroup limit, a per-process resource limit, and a pressure-based killer such as `systemd-oomd`.

## Verified Workflow

### Quick Reference

```bash
# 1. Read the step cgroup limit from inside the step.
cat /sys/fs/cgroup/memory.max            # cgroup v2: bytes, or "max"
cat /sys/fs/cgroup/memory.events         # look at oom_kill and max counters
cat /sys/fs/cgroup/memory/memory.limit_in_bytes   # cgroup v1 alternative

# 2. Compare with the job allocation and the scheduler defaults.
sacct -j "$SLURM_JOB_ID" --format=JobID,ReqMem,MaxRSS,State
scontrol show job "$SLURM_JOB_ID" | grep -i mem
scontrol show config | grep -i DefMemPerCPU

# 3. Check node memory at the same time.
free -k
grep -E 'MemTotal|MemFree|MemAvailable' /proc/meminfo

# 4. Apply the fix: set the limit on the step itself.
srun --mem=0 <command>
```

### Suggested Approach

1. Reproduce the kill. A large pinned host allocation per rank is a reliable trigger. Eight ranks that each pin about 120 GB exceed a 64 GiB step limit at once.
2. Read the limit from inside the failing step, not from the login shell. The step container or cgroup has its own `memory.max`. Compare this value with the node `MemTotal` and with the job `ReqMem`.
3. Compute the likely default. Many sites set `DefMemPerCPU` at 2 GiB. A step that requests 32 CPUs then receives a 64 GiB limit even when the job allocation covers the full node.
4. Check `memory.events`. A nonzero `oom_kill` counter inside the step, together with high node free memory, separates a step cgroup kill from a real node shortage.
5. Add `--mem=0` to the `srun` command line, or give an explicit value that covers the pool plus staging. Keep the job-level `--mem` for the allocation. The job request does not propagate to the step.
6. Verify. Print `memory.max` and `memory.events` from inside the step before and after the change. Run the allocation probe and confirm that `oom_kill` stays at zero and the step completes.
7. When access to the cluster is unavailable, record the values you could read and continue with the documented fix. The diagnosis is complete when the step limit and the kill counter are both identified.

Related evidence, values, and the probe shape are in [notes](slurm-step-memory-does-not-inherit-job-mem.notes.md).

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Added `#SBATCH --mem=0` to the batch script only. | The job cgroup received the full node, but the `srun` step still had its per-CPU default limit. | A step does not inherit the job memory request. Set the limit on `srun`. |
| 2 | Added `--exclusive` to the allocation. | Exclusivity changes node placement, not the step cgroup limit. The kill continued. | Node exclusivity is not a memory guard for steps. |
| 3 | Read the job-level cgroup from inside the allocation and saw the full node value. | The measurement was taken in the job cgroup, not in the step cgroup where the ranks run. | Measure `memory.max` inside the failing step. |
| 4 | Sampled node free memory and memory pressure during the run. | Free memory stayed above 1.3 TB and the curve was flat, while the kernel killed ranks against the step limit. | Node-level curves cannot show a step-level kill. Read `memory.events`. |
| 5 | Trusted `sacct` `ReqMem` as proof that the step was unconstrained. | `ReqMem` reports the job allocation, not the step limit. | `ReqMem` and `memory.max` describe different cgroups. |
| 6 | Ran a single-process pinned-allocation probe. | It succeeded because its step shape had a different CPU and memory derivation. | Replicate the multi-rank step shape, or read the limit directly. |

## Results & Parameters

### Configuration

```yaml
# Batch script: the allocation requests all node memory.
sbatch:
  mem: 0
  exclusive: true

# Step command: the limit must be set here as well.
srun:
  mem: 0            # or an explicit value: pool + staging + overhead
  cpus_per_task: 32 # keep the value small; it no longer limits memory
  container:
    writable: true
    mount_home: false
```

### Expected Output

- Before the fix, the node reports about 1.8 TB free, and the step reports `OUT_OF_MEMORY` with `memory.events oom_kill` equal to the number of ranks.
- Before the fix, `sacct` shows `ReqMem` at the full node and `MaxRSS` near the size of one rank's resident set.
- After the fix, `memory.max` inside the step equals the node memory, `oom_kill` stays at zero, and the large pinned allocation completes.

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| GPU serving benchmark harness | 8-rank container step, about 120 GB pinned host pool per rank, 2026-12 | Before the fix every rank was OOM-killed with about 1.8 TB node free. After `srun --mem=0` the step ran to completion. See [notes](slurm-step-memory-does-not-inherit-job-mem.notes.md). |

## References

- [Slurm sbatch documentation](https://slurm.schedmd.com/sbatch.html): the `--mem` option and `DefMemPerCPU`.
- [Slurm srun documentation](https://slurm.schedmd.com/srun.html): step memory options.
- [Linux kernel cgroup v2 memory controller](https://docs.kernel.org/admin-guide/cgroup-v2.html#memory): `memory.max`, `memory.current`, and `memory.events`.
- [cgroup-memory-limit-mimics-infinite-loop-hang.md](cgroup-memory-limit-mimics-infinite-loop-hang.md): a related step memory limit with a different symptom.
- [slurm-memcg-oom-kills-cross-filesystem-copy.md](slurm-memcg-oom-kills-cross-filesystem-copy.md): a related cgroup kill of a small process.