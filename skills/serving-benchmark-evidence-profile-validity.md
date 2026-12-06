---
name: serving-benchmark-evidence-profile-validity
description: "Decide if an internal serving benchmark can justify a configuration profile or an operating-point choice. Use when: (1) a profile is labelled measured but the benchmarked flags may differ from the shipped flags, (2) one low-concurrency run is used to choose a layout, (3) a benchmark ran on a shared pool where other traffic or autoscaling can change the result, (4) rows from different clients or token units are compared."
category: optimization
date: 2026-12-02
version: "1.0.0"
user-invocable: false
tags: [benchmarking, serving, profiles, pareto, concurrency, isolation, speculative-decoding, evidence]
---

# Serving Benchmark Evidence and Profile Validity

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-02 |
| **Objective** | Give a serving profile only the evidence that matches it, and choose the operating point from a curve and not from one corner. |
| **Outcome** | Operational. The checks found three profiles whose cited numbers came from other flags. |

## When to Use

- A cookbook, recipe, or profile says `measured` and cites a benchmark page.
- A benchmark page gives its best row, and a reader wants to copy that row into production.
- The goal is per-user speed and per-GPU throughput together, and the only data is concurrency 1.
- A benchmark ran against a pool that serves other users or that scales on demand.
- Two pages report "tok/s" and you do not know whether input tokens are counted.

## Verified Workflow

### Quick Reference

| Question | Rule |
| ------- | ------- |
| Can this row support the profile? | Only if image, engine, backend, quantization, speculation, cache tier, and parallelism equal the shipped values. |
| Which concurrency? | A sweep from 1 to the limit of the configuration. The limit is the smaller of KV capacity at the request length and the running-request cap. |
| How to compare layouts? | On one node basis (below). |
| Where to run? | On dedicated, static, private capacity, through the real route. |

### Suggested Approach

1. **Diff the evidence against the shipped configuration.** List the flags of the benchmarked run and of the profile. Check each difference that changes speed: speculation method, prefill or decode backend, cache tier, KV dtype, memory fraction, image lineage. One difference turns the row into a hypothesis for that profile. Also check that the cited result file belongs to the arm that the profile names. A latency profile that ships no speculation cannot cite a run that used speculation.
2. **Treat concurrency 1 as a corner.** At batch 1 decode is memory-bound and per-GPU efficiency is at its minimum. The corner favors wide tensor parallelism and speculation, and it hides the gain from packing more replicas on a node. Do not pick a layout from it alone.
3. **Compute node-normalized metrics.** Per-user decode rate is 1000 / TPOT in ms. Per-GPU output rate is the replica output rate times the replicas per node, divided by the GPUs per node. Plot the first against the second for each concurrency. Select by a floor on per-user rate and a ceiling on TTFT. At long input, TTFT can exceed decode time, so report prefill and decode separately.
4. **Isolate the run.** Use dedicated capacity that other users cannot reach and that autoscaling cannot change (private and static). Send requests through the production route, so that the run measures the real path. State how many replicas the node holds. If you load one replica and multiply, label the node figure a projection.
5. **Use one client and one unit.** Pin the harness versions on each page. Report output tokens per second, and not total tokens that include input. Keep rows from an older client, marked `legacy client`; do not delete them.
6. **Check speculation on realistic text.** Acceptance length on random-token input, or on output that loops at temperature 0, overstates the gain of draft-free methods. Re-measure on text with normal repetition before a profile relies on it. For cache tiers use [cache-tier-verdict-depends-on-reuse-shape](cache-tier-verdict-depends-on-reuse-shape.md).

If the shipped flags cannot run at a level (for example, the cap is below the target concurrency), run the cap, record the reason, and do not change the cap inside the benchmark task.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Copy the best row | Cite the top per-GPU row as the profile number. | The row used a faster prefill backend and speculation that the shipped profile does not enable. | The shipped configuration had no measurement. Diff flags first. |
| Reuse latency evidence | Cite decode numbers from speculation runs for a profile that ships no speculation. | Without speculation, time per token was several times higher. | Cite the arm that equals the profile. |
| Choose a layout at concurrency 1 | Compare wide and narrow tensor parallelism at one stream. | The corner hid that the narrow layout packs two replicas per node and wins per GPU. | Compare on the node basis over a sweep. |
| Compare pages directly | Read total tok/s on one page against output tok/s on another. | The units differ by the input tokens. | One unit on every page. |
| Trust draft-free acceptance | Use the acceptance length of a random-input run. | Looping output makes repeated n-grams easy to match. | Re-measure on realistic text. |
| Benchmark on the shared pool | Run beside production traffic with autoscale on. | Other requests and replica changes alter the result. | Use a private static donation or equal isolation. |

## Results & Parameters

### Configuration

```yaml
sweep:
  per_replica_concurrency: [1, 2, 4, 8, 16, "limit"]   # limit = min(KV capacity at request length, running-request cap)
metrics:
  per_user_decode_tok_s: "1000 / TPOT_ms"
  per_gpu_output_tok_s: "replica_output_tok_s * replicas_per_node / gpus_per_node"
selection: "max per_gpu_output_tok_s subject to per_user floor and TTFT ceiling"
isolation: [private, static, no_autoscale, production_route]
page_header: [harness_pins, flags_equal_shipped, unit, replicas_per_node]
```

### Expected Output

A page that lists the harness pins and the isolation, one row per concurrency, both node-normalized metrics, and a statement of which cells equal the shipped flags. A profile moves to `measured` only from such a page.

## Verified On

- Audit of three serving profiles against their benchmark pages: two cited numbers from flags that the profile did not ship, and one chose its layout from concurrency 1 alone.
- The corrective plan: one harness, private static capacity, and a sweep up to the configuration limit.
