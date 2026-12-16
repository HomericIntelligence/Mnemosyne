---
name: serving-engine-startup-phase-isolation
description: "Isolate the failing phase of a serving GPU engine's startup and fix that phase at the runtime layer (mounts, env values, flags, sizing) before rebuilding the image. Record a runtime overlay as a workaround and keep the rebuilt image as the recorded final fix. Use when a serving engine dies during a heavy startup phase (weight load, memory pool, graph capture, warmup) or when an image rebuild is proposed to fix a phase-scoped failure."
category: debugging
date: 2026-12-15
version: "1.0.0"
user-invocable: false
tags: [serving, engine-startup, phases, runtime-overlay, image-rebuild, workaround, final-fix]
---

# Serving Engine Startup Phase Isolation

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. Keep the headings and table
columns below so that the entry stays compatible with corpus retrieval. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-15 |
| **Objective** | Stop phase-scoped serving-engine startup failures from being misread as image failures and stopped early from becoming an image rebuild. |
| **Outcome** | Operational. A serving engine was restored on the same image by isolating the failing phase, applying a runtime-layer fix, and re-pinning the launch config — with the rebuilt image kept as the recorded final fix. |

## When to Use

- A serving GPU engine dies at a specific startup milestone, after a long load or capture phase, and the log carries phase markers.
- A new image is proposed to fix a phase-scoped failure (a missing library, a too-large memory pool, a capture backend that cannot complete, a kernel-generation gate, a warmup that never returns).
- A serving engine is serving only through an unintended fallback path (for example a capture backend that never started) while a rebuilt image is on hold.

Do not use this entry to replace the driver/runtime ABI fit rule — that case is owned by `inference-image-cuda-runtime-fit`. Use this entry to decide the phase and the fix layer, then let that entry own the ABI and platform decisions.

## Verified Workflow

### Quick Reference

```text
1. Read the startup log and find the phase marker of the failure.
2. Name the phase: weight load / pool sizing / prefill capture / decode capture / warmup.
3. Fix the phase at the runtime layer: read-only mount, env value, CLI flag, or sizing flag.
4. Re-pin the serving config and relaunch.
5. Record the runtime overlay as a workaround; keep the rebuilt image as the recorded final fix.
```

### Suggested Approach

1. **Read the log and isolate the phase.** The log shows ordered markers — weight load, memory-pool sizing, prefill capture, decode capture, warmup. Name the phase whose marker is the last before the failure. Each phase carries its own fix layer; a failure in one phase is not evidence about another phase.
2. **Map the failure to the fix layer:**
   - Missing or 0-byte runtime libraries (driver, migration helpers): stage the host libraries as a read-only mount at the library path the image's default search order names, and set the tracer/linker env value that bypasses any stale placeholder registry entry.
   - Pool or graph-capture sizing (allocation failure at the first capture): match the proven reference memory fraction (for example 0.75), not the engine default. A default that leaves too little headroom for the capture turns a healthy engine into an OOM at capture time.
   - Capture backend that spins at the warmup barrier (0% GPU, 100% CPU, log frozen at the capture-begin marker): disable that capture backend and keep the other path working. The capture is a serving acceleration, not a serving precondition.
   - Kernel-generation or platform gate mismatch: stage a patched module, committed and digest-verified, as a read-only mount at the image's Python path of the failing module. Do not silently remove the gate.
3. **Re-pin the launch config and relaunch.** Apply changes to the serving config (not to the image). Verify the engine reaches the warmup and answers the health route before declaring the fix.
4. **Record honestly.** State the runtime overlay and flags as a workaround and the image rebuild (when it exists) as the final fix, with its digest. Present the overlay as a workaround — never as the fix.
5. **Do not propose a full image rebuild to fix a phase-scoped failure.** The rebuilt image remains the recorded final fix, but the workaround lets the lane serve first.

### Expected Output

- Prefill graph capture completes, or the decode capture is deliberately disabled.
- A warmup request completes; the health route answers 200; metrics show the warmup request.
- The staged overlay digest is recorded with the image digest.
- The image-rebuild record names the recorded final fix; the overlay names the workaround.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Default memory fraction with a heavy capture | Kept the engine default memory fraction; the first graph-capture allocation failed with an OOM near the first shape | The default left too little headroom for the capture | Match the proven reference fraction (for example 0.75), not the engine default |
| Default decode capture backend | Kept the full decode capture enabled; the 8-rank warmup barrier spun (0% GPU, 100% CPU) past the hour; log frozen at `Capture target decode CUDA graph begin` | The full decode capture cannot complete at the expected latency | Disable the backend for the phase; the capture is an acceleration, not a serving precondition |
| Launch with no driver mounts | Launched with 0-byte driver/helper placeholders in the image; the engine crashed at the attention-backend stage | Missing host libraries are not resolvable from the image | Mount host libraries read-only at the path the image's default search order names, plus the env value that bypasses the stale placeholder entry |
| Image rebuild to fix a phase-scoped failure | Proposed an image rebuild for a phase-scoped failure; the build did not complete and produced no artifact | The failure was phase-scoped; the image change would not have removed it | Stage the runtime fix and re-pin; keep the rebuilt image as the recorded final fix with its digest |

## Results & Parameters

### Configuration

```yaml
phase_isolation:
  order: [weight-load, memory-pool, prefill-capture, decode-capture, warmup]
  fix_layers: [runtime-mount, env-value, cli-flag, sizing-flag]
runtime_fix:
  staging: read-only mounts of host libraries and patched modules
  digest_check: staged file digest verified against committed source before mount
  repin: the serving config re-pins the fix; the image is not edited
final_fix: rebuilt-image (digest posted) — recorded separately, never presented as the overlay
workaround: runtime overlay + flags — state honestly as the workaround
```

### Expected Output

- Prefill capture completes (or is explicitly disabled), warmup completes, health route answers 200.
- Metrics confirm the warmup request ran.
- The overlay digest is recorded with the image digest.
- The rebuilt image is named as the final fix; the overlay is named as the workaround.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Quantized MoE serving stack on an SM90-only pool | A serving engine was restored from four phase-scoped failures on one image: driver libraries, memory-pool sizing, full decode capture, and a platform-generation gate | [notes.md](./serving-engine-startup-phase-isolation.notes.md) |

## References

- [inference-image-cuda-runtime-fit](inference-image-cuda-runtime-fit.md) — driver/runtime ABI fit and the overlay branch for revision-different images; owns the ABI and platform-gate decisions.
- [containerized-serving-smoke-verification](containerized-serving-smoke-verification.md) — bounded smoke evidence, health-route verification, and no-overstating-the-evidence rules.
- [engine-argument-compat-before-launch](engine-argument-compat-before-launch.md) — flag-compatibility validation before a launch.
- [daemon-startup-environment-provenance](daemon-startup-environment-provenance.md) — explicit startup configuration instead of inherited session environment.
