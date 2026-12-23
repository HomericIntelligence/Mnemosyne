---
name: inference360-dynamic-serving-capacity
license: BSD-3-Clause
description: "Compute and adjust a safe serving request-concurrency limit from the selected checkpoint, allocated GPUs, engine memory allocation, execution mode, and offered workload. Use when: (1) an inference profile needs a request limit, (2) capacity depends on checkpoint KV-cache geometry or exact allocated GPUs, (3) a workload raises the request cap above the existing profile, (4) the engine allocates state from the cap or changes execution mode above a captured batch, or (5) a service proposes an unlimited or current-memory-only concurrency limit."
category: optimization
date: 2026-07-27
version: "1.1.0"
user-invocable: false
tags: [serving, concurrency, capacity, kv-cache, memory, cuda-graph, admission-control, system-profile]
---

# Dynamic Serving Capacity Envelope

**Supporting details:** [notes](./inference360-dynamic-serving-capacity.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-07-27 |
| **Objective** | Derive a safe and useful serving request limit from the checkpoint, allocated GPUs, engine memory allocation, execution mode, and offered workload. |
| **Outcome** | Operational. A capacity planner derives and records a rank-limited request cap. A request cap is also a coupled system setting: it can size memory pools, interact with captured execution modes, and differ from the dynamic token budget at run time. |

## When to Use

- An inference profile needs a safe request-concurrency limit.
- Capacity depends on checkpoint KV-cache geometry, context length, or the exact assigned GPUs.
- A workload needs a higher request cap than the existing profile provides.
- The engine allocates auxiliary memory from the configured cap or captures decode work only up to a batch limit.
- A service asks for an unlimited cap, or a cap selected only from current free memory.
- A scheduler allocation must be measured instead of using an unverified static profile limit.

## Verified Workflow

### Quick Reference

```text
for each candidate request cap:
  recompute auxiliary pools and the usable KV pool that this cap allocates
  full_context_limit = full_context_budget_per_rank_after_those_pools

  if policy = full_context_reservation:
    operating_cap = min(configured_cap, full_context_limit)
  else if policy = engine_token_admission:
    require measured_peak_working_set + recovery_reserve <= usable_kv_pool
    operating_cap = configured_cap

  require target_running_per_rank <= captured_decode_batch_per_rank
  require offered_load < tested_operating_cap with headroom for rank skew

runtime_admitted = min(operating_cap, engine_token_or_kv_admission)
excess_requests = queued
```

Do not set an unlimited cap. Align every upstream admission window with the tested capacity.

### Suggested Approach

1. **Inspect the checkpoint and the exact allocated GPU subset.** Derive
   weight payload, dtype, KV geometry, and context length from the selected
   checkpoint and engine. Use the checkpoint configuration as the context
   authority. Measure or resolve capacity per assigned rank and use the
   minimum rank budget. Clamp a valid reservation budget to at least one.
   Apply an optional upper-bound override as `min(calculated, override)`.
   Persist raw, calculated, effective, shortfall, and override facts.

2. **Declare the admission policy.** A full-context reservation cap assumes
   that every admitted request can hold its full context at the same time.
   Use it when the engine cannot safely manage growth. With engine token
   admission, the engine admits against current allocated tokens, a growth
   reserve, and a usable-pool watermark, and safely queues or recovers excess
   work. A token-admitted cap can exceed the simultaneous full-context
   division, but only after the target peak working set is measured without
   OOM or harmful retraction. Current free memory alone is not a safe cap:
   long outputs continue to grow after admission.

3. **Recompute cap-sized memory for each candidate cap.** Some engines size an
   auxiliary pool from the configured request cap before they admit requests.
   A larger cap can increase that allocation, reduce the KV pool, or fail
   startup. Use the engine's own resolver or a launch probe for the exact
   build and flags. Do not subtract a fixed static reserve from a budget once
   and then change the cap without recalculating both pools.

4. **Bound the captured execution mode.** Record the decode batch range that
   the engine captures for each rank. With active speculation, also check the
   effective verification batch. Requests above the captured range can run
   eagerly. A hard cap may exceed that range, but make no graph-mode
   throughput claim for a target above it. State whether the measured row
   used captured or eager execution.

5. **Separate the hard cap, run-time admission, and offered load.** Use the
   largest memory-valid cap that meets the workload envelope as a hard bound.
   Let engine token or KV admission set the current running count below that
   bound, and queue excess requests. Leave headroom below the tested cap for
   per-rank imbalance and batch fluctuation. A hard cap is a backstop, not a
   request to fill it.

6. **Select one launched profile for the workload.** High-batch long-output
   generation can need a different topology, speculation setting, cache
   policy, memory fraction, prefill limit, graph size, or kernel path than
   low-concurrency serving. A request-cap increase alone is not that profile,
   and one cap does not serve all traffic classes. Select the profile at
   launch from the workload; do not change topology or captured modes per
   request.

7. **Align every admission tier.** An engine can permit more requests while
   a proxy, router, or replica capacity label still enforces the old window.
   Set upstream capacity to the tested value for the partition or replica.
   Use queueing and backpressure above it. The engine's memory admission must
   be able to bind before the hard cap when memory becomes short.

8. **Validate under the offered load.** Record configured and effective caps,
   achieved running requests per rank, peak KV and auxiliary-pool use,
   captured or eager execution, and whether work blocks on the cap or on
   available tokens. Record preemptions, retractions, OOMs, and failures.
   Report steady-state and full-run output throughput. Fail closed before
   launch if checkpoint facts are unavailable or the selected engine has no
   capacity resolver for the chosen policy. Do not stop a running component
   because a record later drifts; report the changed state and the validation
   limit.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| -------- | ---------------- | --------------- | --------------- |
| Static profile cap | Used a fixed small limit for every context profile | It ignored checkpoint weights, KV geometry, memory fraction, and the allocated GPU count | Compute capacity from the checkpoint and allocation. |
| Profile-owned context | Derived context length from the service profile | It duplicated checkpoint configuration and could launch a mismatched sequence limit | Treat the checkpoint configuration as context authority. |
| Host-wide GPU probe | Measured all visible host GPUs before launch | The result included GPUs that were not assigned to the serving step | Scope measurement to the exact scheduler allocation. |
| Raise only the request cap | Increased the cap to reach a higher offered batch while memory fraction, execution mode, and other profile settings stayed fixed | A cap-sized pool can consume more memory and shrink KV, and batches above the captured range can run eagerly | Compute the cap together with its memory pools and captured batch range. |
| Make the cap unlimited or follow only current free memory | Admitted work whenever memory was free at that instant | Long outputs grow after admission. Unbounded admission can cause retraction, recomputation, or OOM | Use a bounded cap with engine token or KV admission and a growth reserve. |
| Raise the engine cap only | Left the upstream capacity window or replica label at its old value | The upstream tier still queued or rejected work below the new engine limit | Align the tested cap and every admission window that can bind earlier. |
| Reuse one profile for low- and high-batch traffic | Changed only concurrency and expected the low-latency recipe to reach its peak | Speculation, topology, caches, kernels, and graph coverage can all favor a different operating point | Launch a separate measured profile for the workload class. |

## Results & Parameters

### Configuration

```yaml
checkpoint: <selected-checkpoint>
gpu_allocation: <exact-assigned-gpus>
gpu_memory_utilization: <per-gpu-fraction>
configured_cap: <candidate-request-cap>
admission_policy: full_context_reservation | engine_token_admission
full_context_limit: <budget-per-rank-after-cap-sized-pools>
cap_sized_pools: recompute_for_each_candidate_cap
token_admitted_requirement:
  measured_peak_working_set: <tokens-or-bytes-per-rank>
  recovery_reserve: <headroom>
graph_execution:
  captured_decode_batch_per_rank: <captured-limit>
  effective_verify_batch_when_speculative: <checked-range>
runtime_admission: min(operating_cap, available_token_and_kv_budget)
offered_load: below-tested-cap-with-headroom
unlimited_cap: false
upstream_window: align-to-tested-partition-or-replica-capacity
profile_selection: launch-time-by-workload
```

### Expected Output

- A recorded capacity envelope with the checkpoint, GPU allocation, configured
  cap, admission policy, calculated rank limit, and effective cap.
- Cap-sized pool and usable KV calculations for the selected cap.
- The captured execution range, actual mode, and target running count per rank.
- Evidence that offered-load admission blocks on tokens only when memory is
  short, or on the cap when memory remains available.
- A measured profile result for the workload, with steady-state and full-run
  output rates and any preemption or failure counts.
- A failure before launch when required checkpoint or engine capacity facts
  are unavailable.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A serving-capacity planner | Dynamic capacity implementation | Focused capacity, manifest, lifecycle, and profiling tests passed for the checkpoint-derived full-context budget. |
| High-batch serving profile review | Cap, memory, and execution-mode review | Review of a measured high-batch profile identified cap-sized memory and graph-coverage boundaries. This entry adds the reusable decision rules; no live run was part of this amendment. See [notes](./inference360-dynamic-serving-capacity.notes.md). |

## References

- [Serving benchmark evidence and profile validity](serving-benchmark-evidence-profile-validity.md)
- [Inference gateway backlog with low engine load](inference-gateway-backlog-low-engine-load-diagnosis.md)
- [External recipe adoption parity](external-recipe-adoption-parity.md)
- [External benchmark configuration match for adoption](external-benchmark-config-match-adoption.md)
