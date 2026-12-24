---
name: inference-image-cuda-runtime-fit
description: "Fit a released inference image to the CUDA ABI floor of the fleet driver before trusting it with a new model. Use when (1) a GPU accelerator is present but a released LLM serving image fails at first CUDA call with 'driver too old (found version XYZXYZ)', (2) the newest image is wanted but the fleet driver is older than the image's CUDA runtime, (3) an upstream platform gate (for example a Blackwell-only variant check) stands between a supported accelerator and a delivered model, or (4) a container image with placeholder driver libraries fails CUDA initialization (for example error 803 or 'No accelerator ... is available') because a host-driver library mount does not match the node driver."
category: tooling
date: "2026-12-04"
version: "1.2.0"
user-invocable: false
tags: [cuda, driver, abis, torch, image, serving, gpu, sglang, vllm, sgl-kernel, gate, host-driver, container-mount]
---

# Inference Image / CUDA Runtime Fit

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-04 |
| **Objective** | Decide the minimal image surgery that lets a released LLM serving image run on an accelerator whose driver is older than the image's CUDA runtime. |
| **Outcome** | Operational — triage recipe and image-adaptation branches documented, including the runtime overlay for revisions that differ from any checkout and the host-driver library overlay for placeholder driver libraries. |

Check two independent facts before investing in a serving image:

1. **Hardware feature set** (compute capability, video memory, API exposed by the GPU).
2. **Runtime/driver ABI** — the CUDA build of the runtime must be ≤ the ABI the installed
   driver serves. A facility chooses the newest image; the runtime may refuse to
   initialize with an error such as `driver too old (found version 12080)`.

A single, cheap slot-level probe answers both facts. It must run where the model will
serve: inference accelerators are not firmware; do not assume a newer driver is
reachable after the fleet is frozen (cloud provider owns it).

## When to Use

- A plan says "use the most recent serving image" and the fleet is known to track an
  older image lineage.
- The CR/DR target image bundles a CUDA runtime whose ABI is higher than the driver
  reports.
- The accelerator supports model inference but the engine refuses to start,
  throwing in the CUDA init call.
- An engine model adapter has a hard platform gate (for example
  `if quantization == "mxfp4" and not is_sm100: raise ValueError(...)`) and the
  gate blocks a supported-GPU case.
- The engine release notes list a kernel that requires a platform generation higher
  than the accelerator, while an older runner code path is claim-eligible.
- A container image ships zero-byte placeholder driver libraries and the launch mounts
  host `libcuda` or `libnvidia-ml` copies, but startup fails at CUDA initialization with
  error 803 ("unsupported display driver / cuda driver combination") or "No accelerator
  ... is available" while `nvidia-smi` shows the GPUs.
- A recipe or mount path selects a host-driver library that was staged for a different
  host driver version or cluster.

## Verified Workflow

### Quick Reference

```bash
# One slot, on the node that will serve:
sbatch --gres=gpu:1 --wrap 'nvidia-smi --query-gpu=name,driver_version,compute_cap --format=csv
python -c "import torch; print(torch.cuda.is_available(), torch.cuda.device_count())"'
```

Interpret the answer:

- compute cap and device count are OK, but the CUDA runtime refuses to initialize
  with `driver too old` → the fleet driver does **not** satisfy the runtime ABI.
- Compute cap plus a runtime initialization that works → the full stack starts.
  This is the only origin of truth for further optimization.

### Suggested Approach

1. **Triage the failure with the slot probe.** Two questions: driver reports
   (a) whose ABI floor matches the runtime build, and (b) which driver version is
   actually installed. `python: cuda.get_device_capability()` does not check ABI.
2. **Choose the image that matches the fleet.** Prefer the latest image with a
   runtime whose CUDA major build the driver can serve. When a deciding model
   adapter was released only on the newer runtime, use the adaptation branch in
   step 3–4, not a class of newer runtime image.
3. **Replace the Python space, keep the compiled runtime.** Serving engines archive
   most model/fork-only logic in Python space (model adapters, optimizer heads,
   quantization override hooks). Keep a base image whose compiled runtime and
   kernels match the driver, then overlay the newer fork tree's Python space.
   Compiled sites (C++/CUDA kernels) stay at the base's build.
4. **Treat the migration of hard gates with a probe.** If you relax (soften) a
   platform gate to validate on a newer release, add the probe: serve a tiny,
   random config through the same engine path (e.g. `moe_runner_backend="marlin"`)
   and compare to a naive reference with the same seeds. Pass p90 error < 0.1
   before trusting quantitative use. Keep the gate's log line as a strong warning
   and grep the log; never silently remove the gate.
5. **Record the delegation**: image name + sha256, base/runtime evidence, probe
   results, and the exact engine behaviors used. Store these with the cookbook
   so a later revisit first re-checks the driver ABI floor.

#### Branch: driver-above-runtime (normal)

- Use the newest accepted image without changes; gate checks are a no-op for the
  targeted accelerator; go straight to the correctness probe only if the model
  needs a recently-introduced kernel.

#### Branch: runtime-above-driver (image adaptation)

- Base: proven runtime and kernels with matching driver.
- graft: overlay only the fork's Python space (approx. `srt/` code) with the
  newer model adapter; reuse the older compatible Python API for the rest.
- Rebuild only the sub-set of the compiled kernels that the newer model needs on
  the lower CUDA major **when that turnaround is short**; otherwise skip that
  model-family kernel if another runner path (e.g. Triton) exists.
- Final test: the correctness probe of step 4.

#### Branch: runtime overlay (target revision differs from the repo checkout)

Use a runtime overlay when the target image's source revision differs from any
checkout or patch stack you can reuse. A stack patch targets the wrong revision
and silently fails to apply; a full-tree replacement breaks the proven runtime.

- Commit one source file that the engine imports at a fixed path (e.g. a model-override module).
  Stage it on the shared root and mount it read-only at the container's python path
  in the launched image. Do not rebuild the image; do not copy the whole tree.
- Apply the patch against the EXACT source text of the target image's revision
  (message strings change across revisions). Fail loudly when the pattern is
  absent. Never guess a patch text against a different revision.
- Digest-check the staged overlay file against the committed repo file
  (byte-for-byte) and record the overlay digest with the image digest in the cookbook.
- Record the image name + sha256 and run the native probe (present file,
  expected functions, patched gate behavior). If the owner rejects the numeric
  probe, the first-generation smoke through the patched engine path is the
  functional ceiling; mark quantitative results unverified.
- Keep the gate's log line. Grep the log. Never silently remove the gate.

#### Branch: host-driver library overlay (images with placeholder driver libraries)

Some images ship zero-byte `libcuda.so.1` or `libnvidia-ml.so.1` placeholders at a library path that shadows the node driver. Mount a host-driver copy read-only over each placeholder and match the copy to the node driver:

- Read the driver version on a node of the target cluster and copy that node's `libcuda` and `libnvidia-ml` files (or a sha256-verified copy). Do not reuse a driver-versioned overlay from a cluster with a different driver. On a newer-driver cluster, the older library makes CUDA initialization fail with error 803 or "No accelerator ... is available", although `nvidia-smi` lists the GPUs.
- Use one stable regular-file path per library under the approved overlay root (for example `host-driver/libcuda.so.host`). Do not use a symbolic link as a mount source: the renderer resolves the path and rejects a source that differs from its configured path. Use a hard link or an atomic copy instead; both resolve to the configured path.
- Keep the running recipe's old versioned path as a hard link to the current bytes while any pin or rollback uses it. Update the recipe and adopt the new pin when the cluster driver changes.
- Check the mount paths with the renderer's validation and record the cluster driver version with the recipe. Verify a first generation after the launch.

#### Branch: unknown ABI mismatch (no worked sample)

- Compute both facts (driver major+minor) with `nvidia-smi` and the runtime
  build's `torch.version.cuda`; compare directly. Do not estimate from a high-
  level statement like "the HTML page says CUDA 13.1" alone.

```bash
python -c "import torch; print(torch.version.cuda)"
nvidia-smi | grep -i driver
```

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Trust that the newest image runs because the accelerator can | The newest published image bundles the latest CUDA runtime; direct allocation failed with `driver too old (found version 12.8.0…)` | Driver 570-family serves ABI ≤12.8; the runtime's CUDA-13 build failed to initialize | The driver/runtime ABI floor is an independent check; the hardware alone cannot certify a newer runtime |
| Replace the whole image and rely on the editable install | Overwrote the base's Python space with the newer tree including a full Python including the newer runtime | Mixed-Python install destroyed the runtime (torch updated to 2.15) | Only replace the model/fork Python layer; structure the merged runtime to keep the proven one |
| Use `srun --gres=gpu:1 --pty` for the probe on a login node | Scheduling on the login node rejected the GPU step-line with "Invalid generic resource" | Login node hosts no GPU-allocs; use sbatch | The probe must be a Slurm batch job; login nodes lack the scheduler grant |
| Patch a single gate blindly | Dropped a raise in a model-overrides file and launched | Wrong leaf: the exact patch pattern didn't match the image's revision (message strings change) | Match the exact source text before operating; fail loudly when a gate text pattern is absent |
| Overlay the wrong line | Edited an installed file in the base image, or pointed the container at an uncommitted staged file, and recorded the overlay digest as the image's identity | The committed source no longer matches the mounted file; the digest is the only honest identity of what the engine runs | Stage one committed, digest-verified source file and mount it read-only; record the overlay digest with the image sha256 |
| Reuse one cluster's driver-versioned host overlay on another cluster | Mounted the older cluster's `libcuda` overlay over the image placeholder on nodes with a newer host driver | `nvidia-smi` showed all GPUs, but the engine failed at CUDA initialization with error 803 or "No accelerator ... is available" | Stage a driver-matched library per cluster and verify the driver on a target node before launch |
| Select a host-driver library with a symbolic link mount source | Pointed the mount at a generic symlink to the current driver file | The renderer rejected the mount source as noncanonical because the resolved target differed from the path | Put a regular file (hard link or copy) at the mount path and refresh it atomically |

## Results & Parameters

### Configuration

```yaml
accelerator: <name, compute capability>
driver: <installed version, ABI major.minor>
runtime_image: <name, build-id>
runtime_build: <runtime CUDA major.minor>
probe: "tiny random MoE; compare engine teacher-forced logprobs with the naive reference; PASS if p90 < 0.1"
kept_on_graft: [the proven runtime torch, CUDA kernels, compiled C++ pieces]
overlaid: [model adapters, launch overrides, tokenizer/recipe suites]
gate_softening: keep the logger warning; verify numerics with the probe; grep logs for the warning
host_driver_overlays:
  match: target-node host driver version
  mount_path: regular file (hard link or copy); never a symbolic link
  refresh: atomic replace when the cluster driver changes
  pin_compatibility: keep legacy versioned paths as hard links until all pins move
limit: never fetch the full base image again; reuse the cached squashfs
```

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| An internal Llama-family MoE serving stack on an SM90-only pool (driver 570) | Forced the newest M0050 image off the fleet because its CUDA-13 runtime exceeded the driver; adapted by grafting the newer model code onto the fleet-proven cu128 base and validating the marlin path numerically | [notes.md](./inference-image-cuda-runtime-fit.notes.md) |
| A multi-cluster GPU serving deployment | One cluster's driver-versioned host library was mounted on a cluster with a different driver; startup failed with CUDA error 803 or no accelerator until the driver-matched library was staged as a canonical hard link; smoke then returned HTTP 200 | [notes.md](./inference-image-cuda-runtime-fit.notes.md) |

## References

- [nvidia-gpu-llm-inference-compatibility](nvidia-gpu-llm-inference-compatibility.md) — valos: driver/GPU-bound before this skill's runtime-first leg.
- [forked-engine-model-support-evidence](forked-engine-model-support-evidence.md) — how to read a fork's loader and validator branches as the support matrix; use it to find engine variants per target image.
- [resumable-step-driver-fault-injection](resumable-step-driver-fault-injection.md) — one example of a driver-failure recovery pattern.
