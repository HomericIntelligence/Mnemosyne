# Notes — Declared Resource Shape Before Shared Allocation

## Generalized incident evidence

A private serving platform used a batch scheduler with eight-device nodes. Four workloads used one device per replica, but their recipes declared only parallelism and node count. The recipe schema supplied a resource-shape default of eight devices and 128 CPUs.

The holder allocator computed:

```text
requested devices = replicas in the holder * declared devices per node
                 = 1 * 8
                 = 8
```

The shared-allocation test required the requested device count to be greater than zero and less than the node capacity. Because 8 was not less than 8, the allocator returned no share and emitted an exclusive whole-node request.

The same default also blocked a narrower code-only fix. The node had 128 CPUs and reserved 32 for other work, so the shared CPU budget was 96. A recipe that declared one device but kept the 128-CPU default still failed the budget check. This proved that device count, CPU count, and memory must be declared as one complete shape.

## Remediation pattern

1. Validate candidate recipes with the platform's loader and cluster profile before changing live state.
2. Confirm each candidate resolved to one device, eight CPUs, and bounded memory.
3. Update the deployed recipe copies through the supported configuration path.
4. Move each active pool pin through the documented adopt or restart path.
5. Drain one holder at a time and let the controller re-register it.
6. Verify the replacement request before recycling the next holder.

All four pools reported zero serving replicas before the drain, so no served request was interrupted. The replacement requests used one device, eight CPUs, and bounded memory. The scheduler recorded sharing as allowed and device binding as enforced.

## Decision rule

Use a declaration fix when:

- the schema field already exists;
- the running recipe can state the complete shape; and
- the goal is to correct data, not change release rendering.

Use a code or default change only when:

- the declaration cannot express the required shape;
- older and new readers agree on the new meaning; and
- identity, rendering, slot accounting, and rollback effects are recorded.

## Verification boundary

The evidence covers configuration resolution, scheduler request records, staged launcher scripts, and holder lifecycle. It does not prove long-run engine behavior after allocation. If the workload starts a nested engine step, verify that step separately with the nested-step overlap guidance.