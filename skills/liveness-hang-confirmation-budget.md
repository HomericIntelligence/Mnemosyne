---
name: liveness-hang-confirmation-budget
description: "Bound a liveness contract's unknown verdicts with a separate hang budget so a hung component loses its registration. Use when a health or liveness contract counts only definite failures and treats timeouts as unknown, when a hung component holds a route, allocation, or registration while dead components are evicted, or when you design probe-eviction budgets for a supervisor, router, or service manager."
category: architecture
date: 2026-12-28
version: "1.0.0"
user-invocable: false
tags:
  - liveness
  - health-probe
  - hang-detection
  - eviction
  - recovery-design
  - timeout
  - serving
  - supervisor
---

# Liveness Hang Confirmation Budget

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-28 |
| **Objective** | Give a liveness contract a bounded hang-confirmation path so a hung component loses its registration within a known bound, while a busy healthy component is never killed by a probe timeout. |
| **Outcome** | Operational. A multi-layer serving incident held a hung engine's route and node allocation for over five hours because every health layer counted only definite failures; a two-budget design (definite-failure streak plus unknown streak) closed the gap, passed independent review, and is covered by behavior tests at both acting layers. |

## When to Use

- A liveness or health contract counts only definite failures (connection refusal, non-2xx answer) and treats a probe timeout as "unknown" or "not evidence of death."
- A component is hung — it accepts or half-accepts connections but never answers — and keeps a route, registration, allocation, or job slot, while genuinely dead components are removed correctly.
- You design or review probe-eviction budgets for a supervisor, router, service manager, or an agent-side step wrapper.
- Recovery evidence shows a mixed failure pattern (some timeouts, some refusals, some successes) and no layer confirms the hang.

Do NOT use this skill for:

- Components that restart too often on transient timeouts; that is a restart-storm problem. See [tunnel-health-probe-restart-timeout-storm](tunnel-health-probe-restart-timeout-storm.md).
- Diagnosing why one specific component went down. Classify the outage from scheduler and engine evidence first. See [serving-pool-replica-outage-diagnosis](serving-pool-replica-outage-diagnosis.md).

## Verified Workflow

### Quick Reference

```text
Two independent, cross-resetting streaks on every probe verdict:

  ok                -> reset BOTH streaks
  definite failure  -> definite += 1; unknown = 0
                       definite >= N_def (small, e.g. 3)   -> confirm dead
  unknown (timeout) -> unknown += 1
                       unknown >= N_unk (generous, e.g. 20) -> confirm hung

Confirmation runs the EXISTING recovery path (terminate the direct child,
remove the route, replace) and emits ONE bounded log line. Never create a
new stop path for the hang case.
```

### Suggested Approach

1. Enumerate every layer that can act on health: the in-agent step wrapper, the supervisor route pass, the router's own probe. A hang must be confirmable by at least one layer. Prefer the fastest layer for termination and a slower layer for route removal.
2. Classify each probe verdict into three classes: `ok`, `definite failure` (refusal, non-2xx), `unknown` (timeout, raised probe error). Keep the classes distinct in code, not only in comments.
3. Never merge `unknown` into the definite-failure budget. A healthy but busy component can time out under load, and merging causes false kills.
4. Never discard `unknown`. A hung component then produces no definite failure, every definite-failure budget stays at zero, and the component holds its registration indefinitely. Give `unknown` its own consecutive budget.
5. Size the unknown budget so the confirmation bound exceeds the worst realistic busy response time. For a local probe with a 5 s timeout and a 15 s interval, 20 consecutive unknowns bound detection at about 6.7 minutes. For a remote probe, scale with the probe interval and the service's slowest legitimate answer.
6. Reset semantics: a success resets both streaks; a definite failure resets the unknown streak. The definite counter is not reset by unknowns. Document this mixed-pattern behavior so a reviewer can check the bound in every pattern.
7. Wire confirmation into the existing recovery path and keep one bounded log line per confirmation. A failed teardown retries on the next pass; the streak stays at budget, so the retry is bounded.
8. Keep budgets as module constants, or one documented config key. Do not add per-recipe knobs unless engines differ materially in health-endpoint behavior.
9. Test four behaviors: confirmation within budget plus one probe interval; reset on success; reset on definite failure; the definite-failure path unchanged. Drive the real caller path (the real step lifecycle or the real route pass), not a reimplementation.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Count a timeout as evidence of death and fold it into the definite-failure budget. | Count every failed probe, timeout included, toward the dead threshold. | A healthy but busy component can time out under load (long prefill, queued event loop); the budget then kills it. | Keep the unknown budget separate and generous; a single timeout is never proof of death. |
| Treat a timeout as unknown and never count it. | The pre-fix state of every layer in the source incident: timeouts stopped nothing and counted nowhere. | A hung component that never produces a definite failure bypasses all budgets; it held route, allocation, and registration for over five hours while traffic kept arriving. | Unknown needs its own bounded consecutive budget, not silence. |

## Results & Parameters

### Configuration

```yaml
# Shape of the two budgets (values from the validated implementation):
definite_failure_threshold: 3    # consecutive definite failures confirm dead
hang_threshold: 20               # consecutive timeouts confirm hung
reset_on_success: true           # ok resets both streaks
reset_unknown_on_definite: true  # a definite failure resets the unknown streak
probe_interval_s: 15
probe_timeout_s: 5
# Detection bound = hang_threshold * (probe_interval_s + probe_timeout_s)
#                ~= 20 * 20 s ~= 6.7 minutes at these values
```

### Expected Output

- A hung component loses its registration within the detection bound plus one probe interval; the supervisor or daemon replaces it.
- A healthy but busy component is never killed by probe timeouts alone.
- Exactly one log line per confirmation, carrying the streak count and the budget as evidence.
- The definite-failure path is unchanged; its existing tests still pass.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Multi-layer inference serving platform | Incident-driven design: a hung engine held its route, a multi-GPU allocation, and its registration for over 20 hours; the two-budget design closed the gap in the agent-side wrapper and the supervisor route pass. Implemented, independently reviewed twice, covered by behavior tests at both layers. | See [notes.md](liveness-hang-confirmation-budget.notes.md) |

## References

- [tunnel-health-probe-restart-timeout-storm](tunnel-health-probe-restart-timeout-storm.md) — the opposite failure mode: too many restarts on transient timeouts.
- [readiness-probe-over-log-watcher](readiness-probe-over-log-watcher.md) — choose the probe source (the service itself) before tuning budgets.
- [serving-pool-replica-outage-diagnosis](serving-pool-replica-outage-diagnosis.md) — classify a specific replica outage before changing recovery behavior.