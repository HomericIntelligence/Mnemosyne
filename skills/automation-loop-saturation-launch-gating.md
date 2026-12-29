---
name: automation-loop-saturation-launch-gating
description: "Gate and size an issue-automation loop against a shared, saturable model gateway. Use when: (1) about to launch or relaunch a loop whose planner, reviewer, and implementer models are served by one gateway, (2) a run failed with HTTP 429 'global request queue is full', HTTP 503, or 'timed out waiting for an admission slot', (3) choosing --max-workers, --parallel-repos, or a provider-concurrency flag, or (4) a shared circuit breaker opened (circuit_open) and failed items that never reached the provider."
category: tooling
date: 2026-12-28
version: "1.0.0"
user-invocable: false
tags:
  - automation-loop
  - gateway
  - saturation
  - concurrency
  - max-workers
  - rate-limit
  - circuit-breaker
  - launch-gating
---

# Automation Loop: Saturable-Gateway Launch Gating and Load Control

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-28 |
| **Objective** | Keep a model-automation loop from launching into, or overwhelming, a saturated shared provider gateway. |
| **Outcome** | Operational. A high-worker run into a saturated gateway failed most planning and review jobs and tripped a shared breaker. Probing capacity and sizing the worker window turned the relaunch into an explicit hold-or-launch decision. |

## When to Use

- About to launch or relaunch an issue-automation loop whose planner, reviewer, and implementer models are served by a shared gateway.
- A prior run failed with provider overload signatures: HTTP 429 `global request queue is full` / `scheduler_queue_full`, HTTP 503, or `timed out waiting for an admission slot` / `front door capacity exhausted`.
- Choosing `--max-workers`, `--parallel-repos`, or a provider-concurrency flag for the run.
- A shared circuit breaker opened (`circuit_open`) and began failing items that did not themselves reach the provider.

## Verified Workflow

### Quick Reference

```bash
# The real concurrency window is: parallel_repos * max_workers.
# A provider-concurrency flag that only WARNS does not shrink this window.
# 1. Size the window to the gateway: lower --max-workers / --parallel-repos.
# 2. Probe each role model and require the expected token in the output.
# 3. If the planner or reviewer returns 429 / 503 / an admission-slot timeout,
#    HOLD the launch (or shrink scope). Do not force the run.
```

### Suggested Approach

1. **Know what actually bounds concurrency.** The effective window is
   `parallel_repos * max_workers`. A flag whose help text says it warns when the
   window exceeds a provider bound does not reduce the window; it only logs. To
   cut provider load, lower `--max-workers` or `--parallel-repos`. Do not set a
   warning-only concurrency flag and expect it to protect the gateway.
2. **Probe current capacity, not just liveness.** A model that answered a probe
   minutes ago can return 429 `global request queue is full`, 503, or
   `timed out waiting for an admission slot` once load arrives. Require the
   expected token in the probe output; an exit code is not liveness. Saturation is
   often sustained across minutes, so one good probe is not proof of capacity.
3. **Gate the launch on the probe.** If the planner or reviewer model is saturated,
   hold the launch or reduce scope. Forcing a large batch into a saturated gateway
   makes most jobs fail and wastes the worker window.
4. **Read a cascade as one load symptom.** A shared circuit breaker opens after
   consecutive provider failures, then fails later items fast with `circuit_open`
   even though those items never reached the provider. Treat that as one saturation
   event, not many independent bugs, and do not file one issue per failed item.
5. **Re-probe before each relaunch.** A probe is valid only for the moment it ran.
   After a failure, re-probe, lower the worker window, and relaunch. If the
   planner or reviewer models are still saturated, hold again.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Rely on a provider-concurrency flag to cap load | Set the concurrency flag equal to the worker count, expecting it to bound provider requests | The flag only warns when `parallel_repos * max_workers` exceeds the cap; it never reduces the window, so the full worker load still reached the gateway | A flag named like a limit may be warning-only. Verify what bounds the resource and size the real lever (`--max-workers`) |
| Launch a large batch at high worker count | Admitted a large issue batch with a high `--max-workers` against a shared gateway | The gateway queue filled; most jobs failed on 429 / 503 / admission-slot, and the shared breaker opened, cascading `circuit_open` across unrelated items | Size workers to the gateway's measured capacity, probe before launch, and hold when saturated |
| Treat one good probe as sustained capacity | Probed models OK, launched, then hit saturation | A probe is point-in-time; queue depth and the serving set change, so a model that answered moments ago can 429 / 503 under load | Re-probe before launch and before each relaunch after a failure |

## Results & Parameters

### Configuration

```yaml
concurrency_window: parallel_repos * max_workers   # the real bound
provider_concurrency_flag: warn-only               # never shrinks the window
load_lever: lower --max-workers / --parallel-repos
prelaunch_probe: require expected token per role model
hold_condition: planner or reviewer 429 / 503 / admission-slot timeout
```

### Expected Output

- The run header records the worker window and the probed role models.
- A saturated planner or reviewer produces an explicit hold or a reduced-scope
  launch, not a mass 429 / 503 failure.
- `circuit_open` failures are read as one saturation symptom, not many bugs.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A model-automation loop over a shared gateway | High-worker run saturated the gateway; relaunch held on 429 / 503 probes | [notes](automation-loop-saturation-launch-gating.notes.md) |

## References

- [automation-loop-backlog-cost-scaling](automation-loop-backlog-cost-scaling.md) — cost, telemetry, and batching; this entry adds the warning-only concurrency flag and the saturation launch gate.
- [automation-loop-random-model-pool-operation](automation-loop-random-model-pool-operation.md) — probe-for-liveness and serving-set rotation; this entry adds capacity gating and the hold decision.
- [automation-ambient-cwd-repo-resolution-breaker-cascade](automation-ambient-cwd-repo-resolution-breaker-cascade.md) — a different trigger for the same shared-breaker cascade mechanism.
