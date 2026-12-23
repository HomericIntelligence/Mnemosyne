---
name: serving-derived-admission-partition-budget
license: BSD-3-Clause
description: "Keep per-model concurrency and admission queue limits within a global router budget when model partitions are derived from a default partition and dynamic registration bypasses seeded defaults. Use when: (1) raising per-replica concurrency or admission queue sizes, (2) model partitions copy a shared default partition, (3) models can load dynamically on lanes without a seeded model file, or (4) router startup rejects partition queues above the global queue size."
category: architecture
date: 2026-12-23
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [serving, admission, concurrency, queue-budget, config-layers, derived-partitions, dynamic-registration]
---

# Derived Admission Partition Queue Budget

## Overview

| Field | Value |
| ------- | ----------- |
| **Date** | 2026-12-23 |
| **Objective** | Raise per-model concurrency and admission queue limits on every lane, cluster, and engine variant without exceeding the global queue budget or leaving dynamically loaded models on an old default cap. |
| **Outcome** | Operational. Effective partition limits were resolved from shared defaults and cluster overlays, all partition queue sums stayed within the global budget, and dynamically loaded models received the target per-replica cap. |
| **Verification** | verified-local: rendered contexts, focused configuration tests, and generated-reference checks passed. |

## When to Use

- You raise the maximum concurrent requests or admission queue size for a serving model or for all replicas of a model family.
- Effective per-model router partitions are derived by copying a shared default partition and replacing only the per-replica capacity.
- A lane can dynamically register a model that has no seeded per-lane default, or a cluster overlay must carry a limit that stays absent from the shared default.
- The router validates the sum of partition queues against one global queue budget at startup, while a policy-layer validator checks only the declared partitions.
- The model has several engine variants or cluster views that replace engine fields wholesale.

## Verified Workflow

### Quick Reference

```text
1. Resolve effective partitions per lane and cluster: declared plus derived.
2. Sum every partition queue and require the sum <= the global queue budget.
3. Cover shared lane defaults, per-cluster overlays, and zero-floor dynamic models.
4. Check server concurrency in every resolved engine variant and cluster view.
5. Render every context, run focused tests, and update generated limit docs and launch digests.
```

### Suggested Approach

1. **Separate declared and derived partitions.** A model override often copies a default partition and changes only the active-request capacity. The derived partition inherits the default queue size unless the model setting or overlay sets an explicit queue size. Count both the base partitions and every derived model partition before you choose queue values.

2. **Calculate the effective queue sum before the change.** Multiply the inherited queue size by the number of derived partitions, then add every declared partition. Require the result to be less than or equal to the global queue budget in every context. If it exceeds the budget, raise the global budget, add an explicit per-model queue override, or stop inheriting the oversized default queue. Do not rely on a policy-layer validator that sums only declared partitions: the router checks the rendered configuration at startup and rejects an over-budget sum.

3. **Apply limits at the layer the runtime resolves.** Put lane-wide values in the shared lane defaults and cluster-specific differences in cluster overlays. A model that a lane can load dynamically but does not list in its seeded defaults falls back to the default partition capacity. Add a zero-floor lane entry plus cluster overlays with the target capacity so dynamic registration resolves the target cap. If the lane must not serve the model, refuse that load explicitly instead.

4. **Verify engine concurrency separately from router capacity.** The server concurrency limit and the router per-replica capacity are different layers. An engine variant can replace every engine-specific field wholesale, and a cluster view can override the recipe. Resolve the effective recipe for each engine variant and cluster, and confirm both the base recipe and every selected variant have the target concurrency.

5. **Verify the effective behavior before merge.** Render every registered context and check that each target partition resolves the intended capacity and queue size, the partition queue sum stays within the global budget, and every dynamic-load path receives the target cap. Run focused configuration and launch-render tests, regenerate operator-facing limit tables, and recompute any launch-command digest. If a rebase brings an independent recipe change, preserve both changes and recompute the digest from the resolved tree.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | ------------- |
| Attempt 1 | Raised only the default partition queue size while model overrides copied that partition. | Every derived model partition inherited the larger queue, so the sum across partitions exceeded the global queue budget. The policy-layer validator passed because it summed only declared partitions, but router startup rejects the rendered sum. | Sum all effective partitions, including derived model partitions, against the global budget before you choose queue sizes. |
| Attempt 2 | Raised the cap in shared defaults for registered models only. | A lane could register another model dynamically. Its generated model record carried no per-replica cap, so the router put it on the default partition cap and the requirement missed that replica. | Add a zero-floor lane default and cluster overlays with the target cap, or refuse the unsupported dynamic load explicitly. |
| Attempt 3 | Changed recipe concurrency and later rebased over an independent recipe update. | The old launch-command digest and the measurement comment described the old concurrency, and the merged recipe flags could silently drop either change. | Keep the measured value distinct from the shipped value, preserve both changes during conflict resolution, and recompute the launch digest from the resolved tree. |
| Attempt 4 | Copied limits from an issue or earlier snapshot without recomputing the effective values. | Parallel changes had moved the base recipe and the global queue budget, so the recorded numbers and generated reference no longer matched the rendered configuration. | Derive the final values from the resolved configuration and regenerate the reference output. |

## Results & Parameters

### Configuration

```yaml
admission:
  queue_size: <global_budget>              # Sum ceiling for all partitions.
  default_partition:
    capacity_per_healthy_replica: <default_cap>
    queue_size: <default_queue>            # Inherited by derived model partitions.
  model_overrides:
    <model>:
      capacity_per_healthy_replica: <target_cap>
      queue_size: <explicit_queue_or_inherited>
  invariant: sum(every_partition.queue_size) <= admission.queue_size
```

```yaml
engine:
  recipe: <base_recipe>
  variant:
    engine: <other_engine>
    max_concurrent_requests: <target_cap>  # Variant replaces engine fields wholesale.
  clusters:
    <cluster>:
      max_concurrent_requests: <resolved_cap>
```

### Expected Output

- Every target model resolves the target router capacity on every cluster.
- Every target model partition has a queue size at or above the required upstream minimum.
- The sum of all effective partition queues stays within the global queue budget in every context.
- A dynamically loaded model receives the target capacity instead of the default partition cap.
- Every selected engine recipe and cluster view sets the target server concurrency.
- Focused tests, rendered-context checks, and generated-reference checks pass.

## Verified On

| Project | Context | Details |
| ------- | --------- | ------- |
| Model-serving control plane | Layered deployment configuration with derived model partitions, cluster overlays, and dynamically registered models | Resolved per-context partition sums, verified dynamic-model capacity coverage and engine variants, and passed focused tests and generated-reference checks. See [notes](serving-derived-admission-partition-budget.notes.md). |

## References

- [serving-replica-floor-enablement](serving-replica-floor-enablement.md): resolve the effective configuration layer before you edit a serving setting.
- [serving-idle-baseline-per-model-opt-out](serving-idle-baseline-per-model-opt-out.md): nullable per-model overrides and one resolver for every consumer.
- [inert-registration-policy-omission](inert-registration-policy-omission.md): keep routing and admission layers consistent with model registration layers.
- [inference-gateway-backlog-low-engine-load-diagnosis](inference-gateway-backlog-low-engine-load-diagnosis.md): diagnose admission and queue rejections when load looks low.
