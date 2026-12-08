# Notes: A Slurm srun Step Does Not Inherit the Job Memory Request

Supporting evidence for the diagnosis and the verification. The values below
come from one incident on a shared GPU cluster. All names, identifiers, and
paths are generalized.

## Incident shape

- A batch job requested all node memory with `#SBATCH --mem=0` and
  `--exclusive`, and ran one containerized `srun` step with 32 CPUs and
  eight GPU ranks.
- Each rank allocated a pinned host pool of about 121 GB during startup.
  Eight ranks then pin about 967 GB.
- Every rank was killed by the kernel about three to five minutes into
  startup. The scheduler reported the step as `OUT_OF_MEMORY` and recorded
  "Detected 8 oom_kill events".
- At the moment of the kill the node reported about 1.85 TB `MemFree`, and
  `sacct` reported `MaxRSS` near 64 GB for the step.
- Rounds of retries failed the same way on several nodes, which suggested a
  node defect. A memory preflight gate and per-node sampling did not explain
  the kill, because node memory never dropped.

## The two cgroup values

| Scope | File | Value observed |
| ------- | ------ | ---------------- |
| Job allocation | job cgroup `memory.max` | 1,950,351,360,000 bytes (about 1.95 TB, the full node) |
| srun step | step cgroup `memory.max` | 68,719,476,736 bytes (64 GiB) |
| srun step | `memory.events` | `oom_kill` 8, `max` above 400,000 |

The step limit equals the site default of 2 GiB per CPU times the 32 CPUs
that the step requested. The `#SBATCH --mem=0` value applied to the job
allocation only. The `srun` command line had no `--mem` value, so the step
used the per-CPU default.

## Discrimination between the candidate causes

- A real node memory shortage would lower `MemFree` and raise pressure. The
  measurements showed a flat curve with more than 1.3 TB free.
- A pressure-based killer such as `systemd-oomd` also acts on pressure. The
  decisive counter was `memory.events oom_kill` inside the step, which
  identifies the kernel OOM killer against that cgroup.
- A per-process limit (`RLIMIT_AS` or `RLIMIT_MEMLOCK`) would fail the
  allocation call in one process, not kill all ranks at once with oom
  counters. The step cgroup limit explained every observation.

## Probe that isolated the environment

A probe job ran one containerized `srun` step with the same flags as the
failing step and did eight concurrent, staged pinned allocations of about
15.1 GB each. Before the fix, the ranks were killed at about 30 GB per rank,
and the step cgroup showed `oom_kill` equal to the rank count. After the fix,
the same step reported `memory.max` at the node value and `oom_kill` at zero.

A single-process probe with a different step shape succeeded before the fix.
This result is a false negative. Always replicate the multi-rank step shape,
or read the step limit directly.

## Fix

```bash
srun --mem=0 --container-image=... --container-writable <command>
```

Keep `#SBATCH --mem=0` on the allocation. The explicit step value makes the
step cgroup cover the pinned pool, the weight or artifact staging, and the
process overhead.

## Verification checklist

1. Inside the step, `memory.max` equals the node memory or the explicit value.
2. `memory.events` shows `oom_kill` at zero before and after the large
   allocation.
3. The step completes, and `sacct` reports `COMPLETED`.
4. The probe with the multi-rank shape and the large pinned pool passes.

## Generalization note

The incident involved a specific serving stack and a specific host cache
implementation. The mechanism does not depend on either one. Any step that
pins large host memory, or that stages large artifacts, can hit the same
per-CPU default.