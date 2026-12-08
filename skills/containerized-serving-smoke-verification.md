---
name: containerized-serving-smoke-verification
description: "Prove that an approved, sealed serving image and its matching checkpoint serve bounded requests through a scheduler container plugin. Use when a sealed serving image needs bounded pre-gate evidence, a server launched inside a container step must be verified live, or a smoke PASS is about to be reported as more than mechanism evidence."
category: evaluation
date: 2026-12-08
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [container, serving, smoke, health, verification, evidence-boundary, interpreter, slurm, checkpoint]
---

# Containerized Serving Smoke Verification

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. Keep the headings and table
columns below so that the entry stays compatible with corpus retrieval. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-08 |
| **Objective** | Prove that a sealed serving image and its matching checkpoint actually serve bounded requests, launched inside the scheduler's container step, without overstating the evidence. |
| **Outcome** | Operational. One direct smoke reached the health route within the deadline and answered one short completion with a terminal stop. The evidence was recorded as mechanism-only, and the remaining serving and release gates stayed with the owning serving process. |

## When to Use

- An approved, sealed container image and its matching checkpoint need bounded pre-gate evidence before a larger serving or release gate.
- A server is launched through the scheduler's container plugin and must be verified against the live routes, not the log.
- A health check or log line looks green, but a real request has not been issued yet.
- A smoke result is being written up and must not be reported as production, pool, or release readiness.

Do not use this skill to judge full model quality, throughput, MTP, routed or gateway serving, or production pool readiness. Those claims need the owning serving or release process and its receipts.

## Verified Workflow

### Quick Reference

```text
1. Launch the engine with the interpreter the image actually ships, not the host python.
2. Pass the container environment explicitly: library paths, flags, and host overlays.
3. Poll the live health route with a finite deadline; fail loudly on timeout or early exit.
4. Issue ONE bounded completion; assert a terminal finish and nonempty content.
5. Record exactly what was proved; hand the remaining gate to the serving owner.
```

### Suggested Approach

1. **Use the image's interpreter.** A launch through the container step with the host python fails at import — a missing module or missing stack in the image's view — and proves nothing about the image. Launch with the interpreter the image ships.
2. **Pass the container environment explicitly.** The scheduler container plugin does not inherit the submission shell's state. Carry required library paths and host overlays, and every engine flag, as explicit container arguments or environment values. Do not rely on variables that the launcher happened to export.
3. **Wait on the live route.** Poll the health route with a finite deadline. Fail loudly and cleanly on a timeout or an early exit. Log lines show boot order, not readiness. A log line is not a response.
4. **Issue one bounded request.** Send one short completion and require an HTTP success, nonempty content, and a terminal finish. Use a small completion budget; the point is mechanism, not measurement.
5. **Record only what passed.** Report the health answer, the one completion, the GPU width and engine settings, and the scope limits. Name the unproven items (routed or gateway serving, full protocol coverage, production pool readiness, performance sizing, MTP) and hand the remaining gate to the serving owner.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Launch with the host interpreter inside the container step | A server was started with the node's own python inside the container step | The import failed against the stack the image actually provides, so the engine never booted. The run masked the image and told no useful fact about it. | Always launch with the interpreter the image ships, and treat an early import or startup failure as a launch-contract defect before any engine claim. |
| N/A | The corrected bounded rerun used the image interpreter and passed. | No further failure was recorded. | A passing corrected rerun is evidence; absent a recorded failure, do not add rows that are not real. |

## Results & Parameters

### Configuration

```yaml
launch:
  interpreter: the interpreter the image ships (not the host python)
  container_environment: explicit arguments and env values only
  host_overlay: mount a host-driver overlay read-only when the image needs it
health:
  route: live health route
  deadline_seconds: finite; kill the server and exit nonzero on timeout or early exit
completion:
  budget: one bounded request
  assertions: [http_200, nonempty_content, terminal_finish]
evidence_scope: mechanism-only; hand remaining gates to the serving owner
```

### Expected Output

- Health route answers within the deadline.
- One completion returns HTTP 200 with nonempty content and a terminal finish — for example `finish_reason: stop`.
- A report that names the engine settings, GPU width, the health and completion results, and the exact scope limits, then hands the remaining release or production gate to the owning serving process.
- Nothing in the report claims production readiness, full protocol coverage, or performance sizing that the run did not prove.

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| A private approved serving image and matching checkpoint | Bounded direct smoke on a GPU-enabled Slurm fleet | One corrected bounded rerun reached the health route and answered one terminal-stop completion on the two-GPU width. Full readiness handed back to the serving owner. Project-specific identifiers, image digests, paths, and cluster names were generalized away; see [notes](containerized-serving-smoke-verification.notes.md). |

## References

- [Two-Party Live Test Inside a Donor Allocation](two-party-live-test-inside-donor-allocation.md) — same container-plugin launch shape, different decision: distributed rank coordination inside a scarce allocation.
- [Slurm-Scheduled Serving Benchmark Sweeps](slurm-scheduled-serving-benchmark-sweeps.md) — same container-boundary contract: environment transfer, user-site package shadowing, and explicit payload arguments.
- [Local Agent Server: Prompt Envelope Verification](local-agent-server-prompt-envelope-verification.md) — verify through the real client, not a lone completion; this entry covers the narrower bounded smoke that a larger gate is built on.
- [Inference Image / CUDA Runtime Fit](inference-image-cuda-runtime-fit.md) — driver/runtime ABI fit checks before a serving image is trusted on the serving host.
- Live evaluator smoke evidence is in review in the knowledge repository as an open PR; it covers a gateway-backed evaluator, not a direct containerized smoke.
