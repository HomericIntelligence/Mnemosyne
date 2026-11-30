---
name: slurm-nested-step-gpu-overlap
license: BSD-3-Clause
description: "Share the devices that a parent scheduler step holds with a nested step that starts a per-rank engine. Use when: (1) an inner srun with --exact and a GPU --gres request waits while the parent step holds the devices, (2) a caller timeout ends the inner step with exit 124 and the engine never starts, (3) a step exposes fewer GPUs than a rank's base index needs, or (4) several replicas pack one node and each rank must select a different GPU slice."
category: tooling
date: 2026-11-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - slurm
  - srun
  - job-step
  - nested-step
  - gres
  - gpu
  - overlap
  - exact
  - device-visibility
  - packing
---

# Nested Scheduler Step GPU Overlap

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-30 |
| **Objective** | Start a per-rank engine from a nested scheduler step that shares the devices of the step that already holds them. |
| **Outcome** | Successful. The inner step waited until the caller's timeout while the parent step held the GPUs. With `--overlap` and a request for every device, it started at once, and each rank selected its own slice. |
| **Verification** | verified-local. A one-GPU probe returned exit 124 without `--overlap` and exit 0 with it. An eight-GPU node packed with two four-GPU ranks used base indices 0 and 4. Behavior tests cover the generated inner argument vector and the per-rank base. The probe did not measure the per-rank GRES count as a separate failure. |

## When to Use

- A job step starts a nested `srun` for each rank or replica, and the inner command uses `--exact` with a GPU `--gres` request.
- The inner step reports that it is queued or stays pending, the caller's timeout ends it (for example exit 124), and the engine never starts.
- A GPU engine needs more than one device, but the step's device list holds fewer devices than the rank expects.
- Several replicas share one node, and each rank must start its engine on a different GPU base.
- You review generated launch arguments and must decide if an inner step can share the parent step's devices.

Do not use this entry for a read-only inspection of a live job, for a job that another account owns, or for a long-lived interactive session. See the References for those intents.

## Verified Workflow

### Quick Reference

```bash
# Parent step: hold exactly one replica slice of the node.
srun --exact --gres=gpu:<REPLICA_GPUS> --ntasks=1 bash parent.sh

# Inner step, started by parent.sh: share the parent step's devices.
#   --overlap      share CPUs, memory, and GRES with the steps that hold them
#   --gres <ALL>   expose every device that a rank may select
srun --overlap --exact --gres=gpu:<ALL_GPUS> --ntasks=1 \
  python -m <ENGINE> --base-gpu-id "$RANK_BASE" <ARGS>

# One-GPU job: <ALL_GPUS>=1, base 0.
# Eight-GPU node, two four-GPU replicas: <ALL_GPUS>=8, bases 0 and 4.
```

### Suggested Approach

1. **Set one device count for all ranks, not the per-rank count.** The step's device list follows its own GRES request. A per-rank request hides the other devices, and the higher rank's base index then points outside the exposed list. Request every GPU that a rank may select. If the job owns the node, that is the node's full GPU count. If the job holds part of a node, that is the part the job holds.
2. **Add `--overlap` to the inner step.** A step with `--exact` receives only the resources it requests. Parallel steps wait or are rejected until those resources are free, and the parent step holds them. `--overlap` lets the inner step share CPUs, memory, and GRES with the steps that already hold them. Keep `--exact` if you still want the step limited to its request.
3. **Pin the engine base per rank.** Give each rank a base index that matches its slice in the node device list. Two four-GPU replicas on an eight-GPU node use 0 and 4. An engine parameter such as `--base-gpu-id` selects the first device of the slice.
4. **Prove that the step started.** Read the step state before you read the engine log. A queued step has no engine log, and a longer timeout does not release a device that the parent holds.
5. **Keep the timeout short in a probe.** A blocked step never starts, so a short timeout is sufficient to prove the fault. Do not treat exit 124 as a slow model load.

If the inner step still stays pending with `--overlap`, read the requested GRES in the step record. A request above the GPUs that the job holds on that node cannot be granted, even with sharing.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | The inner `srun` used `--exact` with a GPU `--gres` request and no `--overlap`. | The parent step held the devices. Parallel steps wait until the requested GRES is available unless `--overlap` is set. The inner step stayed queued, the caller's timeout ended it with exit 124, and the engine never started. | A nested step that needs a device its parent holds must use `--overlap`. |

## Results & Parameters

### Configuration

```yaml
outer_step:
  flags: "--exact --gres=gpu:<REPLICA_GPUS> --ntasks=1"
inner_step:
  flags: "--overlap --exact --gres=gpu:<ALL_GPUS> --ntasks=1"
engine:
  base_flag: "--base-gpu-id"
  base_by_rank: [0, 4]     # two four-GPU slices on an eight-GPU node
probe:
  timeout_seconds: <SECONDS>
```

Rules:

- `ALL_GPUS` covers every device that a rank may select. It is not the per-rank count.
- `REPLICA_GPUS` is the part of the node that one replica holds.
- `base_by_rank` starts at 0 and adds `REPLICA_GPUS` for each rank on the node.

### Expected Output

- `scontrol show step <JOB>.<STEP>` shows the inner step in state RUNNING, not PENDING.
- The caller's timeout does not end the inner step with exit 124.
- Each rank's engine lists the devices of its slice and reports a different base index.
- A packed node runs both replicas at the same time, each on its own GPUs.

Diagnosis commands:

```bash
scontrol show step <JOB>.<STEP>              # state and requested GRES
squeue -s -j <JOB> -o "%i %j %T %N %C"       # every step of the job
# inside the step:
printf '%s\n' "${CUDA_VISIBLE_DEVICES:-}"    # the exposed device list
```

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A shared GPU cluster (identifiers withheld) | One-GPU probe, then an eight-GPU node packed with two four-GPU replicas | Exit 124 without `--overlap`, exit 0 with it; bases 0 and 4 on the packed node; behavior tests cover the inner argument vector and the per-rank base. |

## References

- [srun — step allocation, `--exact`, `--overlap`, and `--gres`](https://slurm.schedmd.com/srun.html)
- [slurm-step-lifetime-server-ownership](slurm-step-lifetime-server-ownership.md) — starts a client step with `--overlap` inside another allocation
- [host-bound-admin-cli-overlap-step-release-tree](host-bound-admin-cli-overlap-step-release-tree.md) — sizes a nested step that runs an admin CLI inside a service job
- [inference-gateway-backlog-low-engine-load-diagnosis](inference-gateway-backlog-low-engine-load-diagnosis.md) — runs a read-only GPU probe as an overlapping step