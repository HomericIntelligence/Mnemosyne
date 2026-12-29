---
name: serving-memory-fraction-version-regression
description: "Before calling a serving-engine slowdown a version regression, sweep the engine memory fraction and measure effective KV capacity. Use when a newer engine or build slows at the old memory fraction, memory settings or cache geometry changed, or a parallel benchmark sweep spans multiple nodes."
category: optimization
date: 2026-12-24
version: "1.0.0"
user-invocable: false
tags: [serving, inference, memory-fraction, kv-cache, engine-upgrade, benchmark, throughput, oom, node-variance]
---

# Memory-Fraction Sweep Before Engine-Version Regression

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-24 |
| **Objective** | Attribute a throughput regression to the engine version only after the memory fraction and cache geometry have been tested. A newer engine can need a different safe fraction or prefill chunk size. |
| **Outcome** | Operational. A fraction and chunk-size sweep recovers the loss, and each candidate records effective KV capacity, runtime headroom, and a same-node control before the version verdict is written. |

## When to Use

- A new engine, kernel, or nightly build is slower than the older build at the old memory fraction or prefill chunk size.
- The old fraction hits CUDA OOM or a scheduler allocation failure on the newer build, while a nearby fraction completes.
- The serving engine prints KV token capacity, device-free memory, and runtime allocation errors, and those values can be recorded with throughput.
- A parallel sweep has variants spread across nodes, and the control needs to prove that an arm, not node speed or run order, caused its result.
- A chunk-size or memory-fraction change also changes activation, graph, and retraction headroom.

Do not use this entry for startup-only OOM diagnosis without a throughput comparison; see [serving-engine-startup-phase-isolation](serving-engine-startup-phase-isolation.md). Do not use it for transient long-prompt allocator peaks; see [gpu-oom-long-context-prefill-transient-peaks](gpu-oom-long-context-prefill-transient-peaks.md).

## Verified Workflow

### Quick Reference

```text
Keep engine, model, shape, cache state, and hardware constant.
Run one same-node control at the old memory fraction.
For each candidate fraction:
  measure effective KV capacity, runtime peak, free memory, throughput, and exact shape
  record startup or scheduler OOM separately from valid results
If the fraction is stable but still OOMs on a longer soak:
  reduce the fraction or shrink the prefill chunk and remeasure
Choose the highest measured stable point only with runtime headroom.
Compare each arm with its own same-node control, not with a cross-node mean.
```

### Suggested Approach

1. **Keep one same-node control.** Pin the engine version, checkpoint, prompt
   shape, concurrency, cache state, and allocation. Measure the old memory
   fraction on that node before calling the new build a regression. A newer
   engine at the old fraction is the comparison arm, not a verdict.
2. **Measure effective capacity, not just the fraction.** Read the engine's KV
   token capacity, device-free memory, runtime peak allocation, and the exact
   OOM allocation and free values when they occur. A larger fraction can increase
   KV capacity and total throughput even when it lowers free memory. The useful
   quantity is usable cache after activations, graphs, and runtime growth, not
   the fraction alone.
3. **Sweep the fraction within a safe band.** Start near the old fraction and
   test both directions. A new build may OOM at the old fraction while a slightly
   lower one recovers and improves throughput. Another point can leave less free
   memory but complete more work because the larger KV pool reduces eviction or
   retraction. Do not assume a lower fraction is faster or a higher one is safer.
4. **Bind chunk size to the fraction.** Larger prefill chunks increase activation
   and graph memory at runtime. If a candidate chunk fails with scheduler OOM,
   record its exact allocation and free memory, then shrink the chunk or lower
   the fraction before repeating. A chunk that passed at one fraction is not
   evidence that it fits at another fraction or on another engine.
5. **Use a same-node control per job in parallel sweeps.** Node clocks, driver
   state, thermal history, and run order can move a result by more than the arm
   you intend to measure. Repeat the control on every node or job, and compare an
   arm with the control on that node. Do not average away node differences by
   comparing an arm on one node with a control on another.
6. **Separate failure classes.** Startup validation errors, startup or runtime
   CUDA OOM, engine runtime crashes, and infrastructure loss (missing toolchain,
   checkout, client, or driver) are not slower configurations. Record and remove
   them from the ranking. Rerun cells whose failure is infrastructure-only after
   the shared dependency returns, and say that they were infrastructure failures.
7. **Distinguish one-pass completion from stability.** A fraction that completes
   one exact-shape cell can still fail on a longer soak or on the next chunk.
   Use the advertised full context and a mixed load when the fraction is near
   the cliff. Report the runtime allocation and free headroom that passed, not
   just the fraction. A failed soak means the point was not stable, even if a
   shorter cell passed.
8. **Bind the claim to the measured configuration.** Record engine build, model,
   memory fraction, chunk size, cache state, concurrency, seed count, and
   effective KV capacity. A one-seed candidate is a candidate, not an engine
   ranking. Replicate the selected point before using it as a production default.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Blame the engine version at the old memory fraction | The newer build regressed at the old fraction, then failed there with OOM | The old fraction was a different memory setting for that build, not evidence of an intrinsic version regression | Sweep the fraction before assigning cause to the version |
| Assume a lower fraction always helps | Reduced the fraction to create free memory | Smaller KV capacity reduced throughput, while a slightly higher stable fraction recovered it | Measure effective KV capacity and runtime headroom instead of optimizing free memory alone |
| Enlarge prefill chunks at the same fraction | Increased chunk size to reduce scheduling overhead | The scheduler hit CUDA OOM with a multi-GiB allocation | Bind chunk size to the fraction; record exact OOM allocation and free memory |
| Compare an arm on one node with the control on another | Ranked parallel variants by cross-node throughput | Node speed and run order changed the result | Repeat the control on each node and compare each arm with its same-node control |
| Count missing-toolchain cells as engine failures | Treated missing InferenceX or client environment as a slow or broken variant | The cells never produced a valid measurement | Classify the infrastructure loss separately and rerun after the dependency is restored |
| Treat a cached prompt as a cache-speed claim | Counted warmup-cached input as evidence of faster serving | Cache state changes the measured workload | Report cached-token share and cache state with every comparison |
| Use one passing cell as proof of stability | Accepted a fraction that completed one exact-shape run | A longer soak can fail at the same point | Use full context and mixed load before calling a fraction stable |

## Results & Parameters

### Configuration

```yaml
same_node_control:
  required: true
  keep_constant: [engine, checkpoint, prompt_shape, concurrency, cache_state, allocation]
capacity_evidence:
  record: [kv_token_capacity, device_free_gib, runtime_peak_alloc_gib,
           runtime_free_gib, oom_alloc_gib, throughput, exact_shape]
memory_fraction_sweep:
  start_near_previous_fraction: true
  choose: highest measured stable point with runtime headroom
  do_not_assume: [lower_is_faster, higher_is_safer]
chunking:
  bind_to_fraction: true
  on_scheduler_oom: shrink chunk or lower fraction and remeasure
controls:
  parallel_sweep: repeat the control on every node or job
  compare: arm against same-node control
failure_classes:
  - startup_validation
  - runtime_cuda_oom
  - engine_runtime_crash
  - missing_toolchain_or_client_environment
ranking: exclude failure classes from measured ranks
claims:
  single_seed: candidate only; replicate before production default
  record_cached_tokens_and_cache_state: true
```

### Expected Output

- One selected memory fraction and chunk size, with effective KV capacity and
  runtime headroom recorded.
- Each arm has a same-node control and an exact-shape result or an explicit
  failure class.
- A version verdict only after the memory-fraction and chunk-size explanation is
  excluded, with any remaining delta named and measured.
- No failed or infrastructure-only cell appears as a slower engine variant.

## Verified On

| Context | Details |
| ------- | ------- |
| Fixed long-context serving benchmark on H200 | A newer engine failed at the previous memory fraction, recovered at a nearby fraction with more effective KV capacity, and produced the highest measured total throughput. Nearby lower and higher fractions completed with different throughput, proving that the fraction itself was a measurement variable. |
| Parallel variant sweep on several nodes | A same-node control showed that arm throughput alone did not explain every result. Missing shared client/toolchain cells were excluded as infrastructure failures rather than engine regressions. |

## References

- [external-recipe-adoption-parity](external-recipe-adoption-parity.md) — port
  numeric and engine-resolved settings before revalidating them.
- [serving-benchmark-evidence-profile-validity](serving-benchmark-evidence-profile-validity.md) —
  decide what evidence supports a profile and compare like-for-like.
- [inference360-dynamic-serving-capacity](inference360-dynamic-serving-capacity.md) —
  compute request capacity from checkpoint and allocated GPU facts.
- [cache-tier-verdict-depends-on-reuse-shape](cache-tier-verdict-depends-on-reuse-shape.md) —
  keep cache reuse shape separate from tier effects.
- [gpu-oom-long-context-prefill-transient-peaks](gpu-oom-long-context-prefill-transient-peaks.md) —
  isolate transient allocator peaks from steady-state throughput changes.
