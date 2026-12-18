---
name: declared-resource-shape-before-shared-allocation
description: "Prevent a partial-node workload from inheriting a whole-node resource shape when its recipe omits a resource-shape block. Use when shared allocations, donor capacity, or packed serving requests reserve a full node despite a small declared topology, or when a schema default can change scheduler requests."
category: architecture
date: 2026-12-17
version: "1.0.0"
user-invocable: false
tags: [configuration, resource-shape, scheduler, shared-allocation, colocation, defaults, recipe, slurm]
---

# Declared Resource Shape Before Shared Allocation

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-17 |
| **Objective** | Make a shared allocator reserve the resources that a workload recipe actually declares, not the conservative default of a missing shape block. |
| **Outcome** | Operational. Complete declared shapes restored bounded shared allocations; live holders were recycled through the supported lifecycle. |

## When to Use

- A recipe declares a small topology, such as one rank or a small tensor-parallel group, but its scheduler allocation covers a whole node.
- A shared allocator, donor pool, or packed-serving controller derives its request from a resource-shape record.
- The recipe omits that record and a schema default supplies a full-node GPU, CPU, or memory value.
- A code fix looks safe because it can derive one field from parallelism, but CPU, memory, or port fields still block a shared allocation.
- Existing live allocations keep an old request after the recipe or code changes.

Do not use this entry for a one-off interactive job with no memory request. That is a scheduler-request default; see [Slurm queued srun timeout false failure](slurm-queued-srun-timeout-false-failure.md).

## Verified Workflow

### Quick Reference

```text
effective recipe -> resolved resource shape -> allocation request
       ^                    ^
       |                    |-- compare with node capacity and topology
       |-- supported config sync/adopt
```

Read the effective record that the running component resolves. Do not judge the shape from a source template, a generated file, or a scheduler job alone.

### Suggested Approach

1. **Resolve the effective shape.** Load the recipe through the platform's own resolver and print the resolved GPU, CPU, memory, and co-location fields. Include any cluster or serving-profile overlay. A template that looks small can still resolve to a whole-node default.

2. **Compare shape with topology.** Compute the intended device count from the declared parallelism and the number of nodes. Compare it with the node capacity. If the resolved shape equals the full node while the topology is smaller, treat the result as a missing or stale declaration, not as an intentional whole-node request.

3. **Audit every variant and live record.** Search generated recipes, deployed configuration copies, applied pins, and runtime records for the same omission. Fixing one source file can leave the running allocation unchanged.

4. **Declare the complete shape.** Add the full resource-shape block required by the schema: devices, CPUs, memory, and any port or co-location fields that the platform validates. Do not infer memory or CPU from device count alone. A conservative default may be correct for a whole-node recipe, but it is not a substitute for a bounded recipe.

5. **Keep shape ownership in the recipe.** Do not change a schema default or derive a shape inside the allocator unless you have checked rendering, slot accounting, fast-start or donor identity, and older-release readers. A data declaration usually preserves compatibility; a default change can make two releases render the same recipe differently.

6. **Apply through the supported configuration lifecycle.** Update the deployed configuration with the platform's config sync or equivalent administrative path, then move the active pin or restart path that the platform documents. Do not edit a staged scheduler script as the permanent fix.

7. **Recycle live allocations deliberately.** A running allocation keeps the request it was submitted with. Drain or deregister each affected holder through the supported lifecycle, let the controller re-register it, and verify one replacement at a time. Do not cancel unrelated work or hand-edit scheduler state.

8. **Verify both layers.** Check the outer scheduler record for the bounded device count, CPU and memory requests, sharing mode, and binding flags. Then check the nested workload step: it must share the same device pool and select its own slice. See [Slurm nested step GPU overlap](slurm-nested-step-gpu-overlap.md).

9. **Record the capacity effect.** A corrected shape can change derived replicas-per-node and slot accounting. Report the old and new derived counts for every profile you touched, as in [Serving co-location fit ceilings](serving-colocation-fit-ceiling.md).

If the running component cannot be identified, first bind the evidence to the exact deployed revision or runtime record. A staged script, working directory, or tag name is not proof of the code that rendered the request.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Derive only the device count from parallelism | Reduced the resolved GPU count while leaving the CPU default at the node capacity. | The allocator's CPU-budget check still failed, so the request stayed exclusive. | A resource shape is a set of coupled fields. Declare devices, CPUs, and memory together. |
| Edit the staged scheduler script | Changed the rendered request file while the old allocation and controller state remained. | The running job kept its old request, and the next renderer could overwrite the file. | Fix the effective recipe and recycle through the supported lifecycle. |
| Change the schema default | Considered making an omitted shape resolve to a small partial-node request. | Older readers and the current release could render the same recipe differently, and identity digests could rotate. | Keep the declaration in the recipe unless a cross-release change is approved. |

## Results & Parameters

### Configuration

```yaml
parallelism:
  devices_per_replica: 1
  nodes: 1
resource_shape:
  devices_per_node: 1
  cpus_per_task: 8
  memory: 128G
  # Include the platform's port or co-location fields when the shape
  # allows more than one replica per node.
```

Use the field names of your own schema. The important rule is that every resource dimension used by the allocator is declared, not inherited from a whole-node default.

### Expected Output

- The resolved shape is smaller than the node capacity for a partial-node recipe.
- The allocation request has explicit device, CPU, and memory bounds.
- Shared allocations allow other bounded work on the same node.
- Whole-node and multi-node recipes remain exclusive when their declared shape fills the node.
- Each live replacement shows the corrected request before the next holder is recycled.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Private model-serving control plane in front of a batch scheduler | Four partial-node holders requested whole-node allocations because their recipes omitted a resource-shape block. | Complete declared shapes restored bounded requests; live holders were drained and re-registered through the supported lifecycle. See [notes](declared-resource-shape-before-shared-allocation.notes.md). |

## References

- [Slurm nested step GPU overlap](slurm-nested-step-gpu-overlap.md) — nested workload steps must share the holder-visible device pool.
- [Serving co-location fit ceilings](serving-colocation-fit-ceiling.md) — request and capacity changes can change derived co-location counts.
- [Slurm queued srun timeout false failure](slurm-queued-srun-timeout-false-failure.md) — one-off jobs also need explicit bounded resource requests.