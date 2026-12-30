---
name: automation-loop-saturation-launch-gating
description: "Gate and size an issue-automation loop against a shared, saturable model gateway, including an unavailable role model in a user-pinned mapping. Use when: (1) about to launch or relaunch a loop whose planner, reviewer, and implementer models are served by one gateway, (2) a run failed with HTTP 429 'global request queue is full', HTTP 503, or 'timed out waiting for an admission slot', (3) choosing --max-workers, --parallel-repos, or a provider-concurrency flag, (4) a shared circuit breaker opened (circuit_open) and failed items that never reached the provider, (5) a user-pinned role-to-model mapping includes a model with no route, no live replicas, or repeated admission refusal, or (6) an on-demand model load is refused as an operator-only protected tier."
category: tooling
date: 2026-12-29
version: "1.1.0"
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
  - pinned-role-mapping
  - role-model-availability
  - protected-tier
  - operator-only
  - model-substitution
  - user-decision
---

# Automation Loop: Saturable-Gateway Launch Gating and Load Control

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Keep a model-automation loop from launching into, or overwhelming, a saturated shared provider gateway, and resolve a requested role model that cannot serve before the launch. |
| **Outcome** | Operational. A high-worker run into a saturated gateway failed most planning and review jobs and tripped a shared breaker. Probing capacity and sizing the worker window turned the relaunch into an explicit hold-or-launch decision. The amendment adds the pinned-role-model branch: identify operator-only recovery, keep the requested mapping until the user approves a change, and record an approved substitution. |

## When to Use

- About to launch or relaunch an issue-automation loop whose planner, reviewer, and implementer models are served by a shared gateway.
- A prior run failed with provider overload signatures: HTTP 429 `global request queue is full` / `scheduler_queue_full`, HTTP 503, or `timed out waiting for an admission slot` / `front door capacity exhausted`.
- Choosing `--max-workers`, `--parallel-repos`, or a provider-concurrency flag for the run.
- A shared circuit breaker opened (`circuit_open`) and began failing items that did not themselves reach the provider.
- A user-pinned role-to-model mapping includes a model with no route, no live replicas, or repeated admission refusal.
- An on-demand load request for an unavailable role model returns a protected-tier refusal, so only an operator can restore the pool.
- Fewer probed-live models remain than roles in a pinned mapping, and you must decide whether to hold, escalate, reduce scope, or request a substitution.

## Verified Workflow

### Quick Reference

```bash
# The real concurrency window is: parallel_repos * max_workers.
# A provider-concurrency flag that only WARNS does not shrink this window.
# 1. Size the window to the gateway: lower --max-workers / --parallel-repos.
# 2. Probe each role model and require the expected token in the output.
# 3. If the planner or reviewer returns 429 / 503 / an admission-slot timeout,
#    HOLD the launch (or shrink scope). Do not force the run.
# 4. A user-pinned role-to-model mapping is a requirement, not a random pool.
#    Keep it until the user approves a different mapping. A fallback model is
#    a runtime error policy, not permission to replace a role before launch.
# 5. A protected-tier load refusal is operator-only; do not retry the load.
# 6. One client probe timeout is a budget miss, not an unserved verdict.
#    Raise the timeout and retry. Use explicit serving-endpoint refusals or
#    repeated bounded failures to classify a model as unavailable.
# 7. When a requested role model is unavailable, present the verified state and
#    hold, escalate, reduce scope, or ask for an explicit substitution decision.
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
6. **Classify the serving failure with the right evidence.** A client probe
   timeout alone is a budget miss. Raise the probe timeout and retry with a
   finite bound before you exclude that model. Treat a model as unavailable when
   a direct request to the serving endpoint gets an explicit refusal (`no route`,
   `no worker available`, `queue full`, or admission timeout) or repeated
   bounded attempts fail, and the serving inventory confirms no usable capacity.
   A catalog omission is not enough by itself: a declared model can be absent
   from the served catalog. A reported live-replica count is not serving
   capacity: a model with live replicas can still refuse admission.
7. **Check the start path before you wait.** If an unavailable model has a
   positive replica floor, an on-demand load request is refused with a
   protected-tier code and changes no state. Only an operator can start the
   protected-tier pool. Report that recovery boundary instead of retrying the
   load request or waiting for self-service capacity.
8. **Keep a user-pinned role mapping until the user changes it.** A random-pool
   policy can repeat a live model when the pool has fewer entries than roles.
   That rule does not apply to a user-pinned mapping for each role. A configured
   fallback model is a runtime error policy; it is not authority to use the
   fallback for a requested role before launch. If a requested role model cannot
   serve, present the verified state and concrete choices: wait for recovery,
   escalate to an operator, reduce scope, or approve an explicit substitution.
   Do not silently substitute a live model or drop a role model. Ask the user
   for that mapping change; the
   [agent authority and host permissions policy](https://github.com/HomericIntelligence/Athena/blob/main/docs/policies/agent-authority.md)
   applies.
9. **Record the approved mapping and verify admission.** If the user approves a
   substitution, update the launch configuration and its comments or run header
   with the approved mapping and the reason. Stop any wait or monitor that is no
   longer a launch gate. Start the loop with the approved mapping, then confirm
   that the log shows admitted work and that a worker claims an item. For a long
   campaign, use an owned log path and detach the launch from the harness so a
   server restart does not cancel the only supervision record.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Rely on a provider-concurrency flag to cap load | Set the concurrency flag equal to the worker count, expecting it to bound provider requests | The flag only warns when `parallel_repos * max_workers` exceeds the cap; it never reduces the window, so the full worker load still reached the gateway | A flag named like a limit may be warning-only. Verify what bounds the resource and size the real lever (`--max-workers`) |
| Launch a large batch at high worker count | Admitted a large issue batch with a high `--max-workers` against a shared gateway | The gateway queue filled; most jobs failed on 429 / 503 / admission-slot, and the shared breaker opened, cascading `circuit_open` across unrelated items | Size workers to the gateway's measured capacity, probe before launch, and hold when saturated |
| Treat one good probe as sustained capacity | Probed models OK, launched, then hit saturation | A probe is point-in-time; queue depth and the serving set change, so a model that answered moments ago can 429 / 503 under load | Re-probe before launch and before each relaunch after a failure |
| Treat the catalog or a live-replica count as capacity | Read the served catalog and status replicas, then selected the role models | The served catalog hid a declared zero-replica model; another model reported two live replicas but refused admission with queue-full and admission-timeout errors and returned no output for more than 8 minutes | Probe the serving endpoint by output content; catalog membership and replica counts are not admission capacity |
| Retry an on-demand load for a protected-tier role model | Sent an on-demand load request for each unavailable model to restore capacity | Both models had a positive declared floor; the load request returned a protected-tier refusal and changed no state | Check the replica floor and start path first; a protected-tier refusal needs an operator, not a retry |
| Use the one live model for every role without asking | Planned to substitute the only probed-live model for the planner, reviewer, implementer, and fallback roles | The user had pinned a model for each role; a silent swap changed the requested mapping and hid the unavailable models | Keep the requested mapping staged, report the probe evidence, and record the user's explicit substitution approval before launch |
| Classify a model as unserved from one client timeout | Treated a single timed-out probe as proof that the deployment could not serve | Under shared-gateway load a minimal probe can exceed a short timeout while the model is live | Raise the probe timeout and retry a finite number of times; use explicit serving-endpoint refusals or repeated bounded failures for the unavailability verdict |

## Results & Parameters

### Configuration

```yaml
concurrency_window: parallel_repos * max_workers   # the real bound
provider_concurrency_flag: warn-only               # never shrinks the window
load_lever: lower --max-workers / --parallel-repos
prelaunch_probe: require expected token per role model
hold_condition: planner or reviewer 429 / 503 / admission-slot timeout
pinned_role_mapping:
  policy: requirement_until_user_approves_change
  fallback_role: runtime_error_policy_not_launch_authorization
  unavailability_evidence: [explicit_serving_refusal, sustained_probe_failure]
  timeout_rule: one_timeout_is_budget_miss_retry_bounded
  protected_floor_load: refused_operator_only
  decision_to_user: [wait, escalate_operator, reduce_scope, approve_substitution]
  approved_substitution: record_in_launch_config_and_run_header
  launch_verification: worker_claims_item_and_log_shows_admitted_work
```

### Expected Output

- The run header records the worker window and the probed role models.
- A saturated planner or reviewer produces an explicit hold or a reduced-scope
  launch, not a mass 429 / 503 failure.
- `circuit_open` failures are read as one saturation symptom, not many bugs.
- An unavailable role model has an explicit serving-endpoint refusal or repeated
  bounded failures, not only a catalog status or one client timeout.
- A positive-floor model returns an operator-only load refusal; the report gives
  the operator escalation path instead of a load retry.
- The launch uses the requested role mapping, or only the mapping the user
  explicitly approved; the approval and reason are in the launch configuration
  or run header.
- The log shows admitted work after launch.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A model-automation loop over a shared gateway | High-worker run saturated the gateway; relaunch held on 429 / 503 probes | [notes](automation-loop-saturation-launch-gating.notes.md) |
| A pinned-role automation launch over a shared gateway | One role model served, one reported live replicas but refused admission, one had zero replicas and refused self-load as a protected tier; the user approved a single-model substitution and the launch admitted work | [notes](automation-loop-saturation-launch-gating.notes.md) |

## References

- [automation-loop-backlog-cost-scaling](automation-loop-backlog-cost-scaling.md) — cost, telemetry, and batching; this entry adds the warning-only concurrency flag and the saturation launch gate.
- [automation-loop-random-model-pool-operation](automation-loop-random-model-pool-operation.md) — probe-for-liveness and serving-set rotation; this entry adds capacity gating and the hold decision.
- [automation-ambient-cwd-repo-resolution-breaker-cascade](automation-ambient-cwd-repo-resolution-breaker-cascade.md) — a different trigger for the same shared-breaker cascade mechanism.
- [serving-replica-floor-enablement](serving-replica-floor-enablement.md) — a positive replica floor makes the on-demand load path protected-tier and operator-only.
- [session-error-means-unserved-not-stale-catalog](session-error-means-unserved-not-stale-catalog.md) — declared, published, and served states of a model entry.
- [detached-launch-survives-harness-restart](detached-launch-survives-harness-restart.md) — detach a long campaign from the harness and keep an owned log path.
