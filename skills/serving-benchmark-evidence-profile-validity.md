---
name: serving-benchmark-evidence-profile-validity
description: "Decide if an internal serving benchmark can justify a configuration profile or an operating-point choice. Use when: (1) a profile is labelled measured but the benchmarked flags may differ from the shipped flags, (2) one low-concurrency run is used to choose a layout, (3) a benchmark ran on a shared pool where other traffic or autoscaling can change the result, (4) rows from different clients or token units are compared, (5) a campaign requests one token shape but its result blocks measure different input or output token counts per request, (6) a row's delta comes from two arms that differ by more than one engine flag, (7) one arm of an A/B cannot run the shipped acceleration mode such as CUDA graph capture, (8) two arms at the same memory fraction report different KV-cache capacity or concurrency caps, or (9) a whole-cell waiting-queue maximum rejects a capacity-clean arm or hides prefill admission queueing."
category: optimization
date: 2026-12-02
version: "1.3.0"
user-invocable: false
tags: [benchmarking, serving, profiles, pareto, concurrency, isolation, speculative-decoding, evidence, measured-tokens, row-comparability, execution-mode, kv-capacity, queue-observation, prefill-admission]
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
- A campaign requested one input and output length, but its result blocks report different token counts per request.
- A row compares two arms, and you have not listed the flags of both arms.
- One arm of an A/B cannot use the shipped acceleration mode (for example CUDA graph capture), or the report does not state the mode boundary.
- Two arms use one memory fraction, but their boot KV pools or concurrency caps differ.
- A whole-cell waiting-queue maximum rejects every arm, including an arm that reaches target concurrency with zero decode queue.
- A capacity claim must separate persistent decode queueing from prefill admission or startup warmup queueing.

## Verified Workflow

### Quick Reference

| Question | Rule |
| ------- | ------- |
| Can this row support the profile? | Only if image, engine, backend, quantization, speculation, cache tier, parallelism, and execution mode equal the shipped values. |
| Is this row comparable? | Only if the measured input and output tokens per request in the result block equal the shape of the table. The request is not the measurement. |
| Does the delta belong to one change? | Only if the two arms differ by one engine flag. Diff every flag in both arms and the execution mode before you name the cause. |
| Is the execution mode matched? | Compare both arms in one mode. When one arm cannot run the shipped mode, run both arms in the common mode, state that the shipped baseline mode was not measured, and do not call that row a profile measurement. |
| Do the arms have the same cap? | Measure the boot KV pool and concurrency cap for each arm. When the caps differ, label each cap row with its own cap and treat it as a saturation comparison, not a pure engine-change delta. |
| Is observed queueing capacity-hidden? | Split waiting-queue samples by scheduler phase. Use achieved decode concurrency and decode-phase queue for capacity queueing; report prefill admission and warmup queue separately. A whole-cell queue maximum is not a capacity verdict. |
| Which concurrency? | A sweep from 1 to the limit of the configuration. The limit is the smaller of KV capacity at the request length and the running-request cap. |
| How to compare layouts? | On one node basis (below). |
| Where to run? | On dedicated, static, private capacity, through the real route. |

### Suggested Approach

1. **Diff the evidence against the shipped configuration.** List the flags and execution mode of the benchmarked run and of the profile. Check each difference that changes speed: speculation method, prefill or decode backend, cache tier, KV dtype, memory fraction, image lineage, and whether decode uses CUDA graphs or eager execution. One difference turns the row into a hypothesis for that profile. Also check that the cited result file belongs to the arm that the profile names. A latency profile that ships no speculation cannot cite a run that used speculation. For an A/B row, diff both arms and their execution modes, not only the flag in the arm name: an arm labelled with one change can differ by two flags, so the delta is a combined effect. Label it as a combined effect and name every flag that differs. When one arm cannot run the shipped execution mode, run both arms in the common mode for a matched A/B, state that the shipped baseline mode was not measured, and do not promote that row as a profile measurement.
2. **Treat concurrency 1 as a corner.** At batch 1 decode is memory-bound and per-GPU efficiency is at its minimum. The corner favors wide tensor parallelism and speculation, and it hides the gain from packing more replicas on a node. Do not pick a layout from it alone.
3. **Compute node-normalized metrics.** Per-user decode rate is 1000 / TPOT in ms. Per-GPU output rate is the replica output rate times the replicas per node, divided by the GPUs per node. Plot the first against the second for each concurrency. Select by a floor on per-user rate and a ceiling on TTFT. At long input, TTFT can exceed decode time, so report prefill and decode separately.
4. **Isolate the run.** Use dedicated capacity that other users cannot reach and that autoscaling cannot change (private and static). Send requests through the production route, so that the run measures the real path. State how many replicas the node holds. If you load one replica and multiply, label the node figure a projection.
5. **Use one client and one unit.** Pin the harness versions on each page. Report output tokens per second, and not total tokens that include input. Keep rows from an older client, marked `legacy client`; do not delete them.
6. **Verify the measured shape in the result block.** A campaign can request one input and output length and measure another, because template rendering or a different client path changes the token count. Divide the total input and output tokens in the result block by the successful request count, and compare both values with the shape of the table. If they differ, the row is a different workload: keep it out of that table, give the measured shape its own section, and record the excluded file. Do not delete the file, because a recorded mismatch is evidence about the harness.
7. **Measure the KV capacity of each arm.** Use the same memory fraction and request shape for both arms. Record each arm's boot KV pool and the concurrency cap that follows from it. When the caps differ (for example, an alternative weight layout keeps extra state resident), run each arm to its own cap and label the row with the arm and its cap. The cap row compares two saturation points; do not attribute the full delta to the named engine change unless an equal-cap row isolates it.
8. **Separate prefill admission queue from decode queue before you reject a capacity claim.** A server waiting-queue gauge sampled over a full cell includes startup warmup and chunked-prefill admission. A capacity-clean arm can have a large whole-cell queue maximum while its decode batches run at the target concurrency with queue zero. Parse per-batch server log lines or phase-tagged metrics into prefill and decode populations. Use decode-phase queue and achieved running concurrency for capacity queueing. Report prefill admission queue separately as a latency and throughput effect. Do not use a whole-cell zero-queue threshold as an eligibility gate unless the measurement is phase filtered.
9. **Check speculation on realistic text.** Acceptance length on random-token input, or on output that loops at temperature 0, overstates the gain of draft-free methods. Re-measure on text with normal repetition before a profile relies on it. For cache tiers use [cache-tier-verdict-depends-on-reuse-shape](cache-tier-verdict-depends-on-reuse-shape.md).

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
| Trust the requested length | Put a row beside a canonical table because the launch configuration requested the same input and output length. | The result block measured about a third to a half of the requested input per request, so the row was a different workload. | Compare the measured tokens per request in the result block with the table shape before you add the row. |
| Name a delta after one flag | Attribute an A/B gain to the flag in the arm name. | The other arm also removed a second engine change, so the delta combined two effects. | Diff every engine flag in both arms, and label a delta that combines changes. |
| Compare an eager candidate with a graphs-on baseline | Planned the A/B with the production baseline in its shipped graphs-on mode and the candidate in eager mode because the candidate cannot capture CUDA graphs. | The mode difference mixes graph acceleration with the backend change, so the delta does not isolate the backend. | Run both arms in the common mode for the matched A/B, state that the shipped baseline mode was not measured, and keep any graphs-on comparison as a separate labelled row. |
| Read the cap row as a pure backend comparison | Compared the two arms at their KV-derived cap level with the same memory fraction. | The arms booted with different KV pools and caps, so the cap row mixed backend speed with a different saturation point. | Label each arm's own cap, record its KV pool and cap, and treat the cap row as a saturation comparison rather than a pure engine delta. |
| Gate capacity on whole-cell maximum queue | Rejected every arm at the offered concurrency because the whole-cell waiting-queue maximum was one less than the offered concurrency on every arm. | The maximum came from warmup and chunked-prefill admission. Capacity-clean arms ran target concurrency with queue zero on every decode batch log, while cap-limited controls queued during decode. | Split queue samples by scheduler phase; use decode-phase queue and achieved running concurrency for capacity queueing, and report prefill queue separately. |
| Report only decode queue and omit prefill queue | Cleared a capacity-clean arm from all queueing because its decode queue was zero. | The server still held requests in the waiting queue during chunked prefill, which explains part of the latency and throughput cost. | Report decode-phase queue, prefill admission queue, and warmup queue separately. |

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
shape_check:
  source: "result block: total input and output tokens / successful requests"
  compare: "the table's input and output length per request"
  mismatch: "separate section with the measured shape; keep the file"
ab_arms:
  diff: "every engine flag and the execution mode in both arms, not only the named change"
  label: "combined effect when more than one flag or the execution mode differs"
  execution_mode: "run both arms in one mode; state any shipped mode that was not measured"
kv_capacity:
  measure: "boot KV pool and concurrency cap per arm at the same memory fraction"
  unequal_caps: "label each cap row with its own cap; treat it as a saturation comparison"
queue_observation:
  whole_cell_max: "not a capacity verdict; includes warmup and prefill admission"
  phase_split: [prefill, decode]
  capacity_evidence: "decode-phase queue and achieved running concurrency"
  report_separately: "prefill admission queue and warmup queue"
  eligibility_gate: "phase-filtered zero decode queue only"
```

### Expected Output

A page that lists the harness pins and the isolation, one row per concurrency, both node-normalized metrics, and a statement of which cells equal the shipped flags and execution modes. Each row group states its measured input and output tokens per request, and each A/B delta lists the engine flags and execution modes that differ. Each A/B page names the execution mode of both arms and states any shipped mode that was not measured. When the arms have different KV capacities, each cap row names its own cap and states the capacity difference. Queueing claims state the phase split: decode-phase queue with achieved running concurrency, and the separate prefill admission and warmup queue. A profile moves to `measured` only from such a page.

## Verified On

- Audit of three serving profiles against their benchmark pages: two cited numbers from flags that the profile did not ship, and one chose its layout from concurrency 1 alone.
- The corrective plan: one harness, private static capacity, and a sweep up to the configuration limit.
- Second audit: a campaign that requested one input and output length produced result blocks with about a third to a half of the requested input per request, so its rows were segregated and the files recorded. A second row compared two arms that differed by two engine flags, and the delta is labelled as a combined effect.
- Third audit: an A/B compared a production backend with an alternative backend that cannot capture CUDA graphs, so both arms ran eager and the page records that the shipped graphs-on baseline was not measured. The arms also booted with different KV pools at one memory fraction; each cap row names its own cap and the page treats the cap delta as a saturation comparison.
- Fourth audit: a long-context concurrency sweep recorded the same whole-cell waiting-queue maximum on every arm because the maximum covered warmup and prefill admission. Decode batch logs showed target concurrency with zero queue on capacity-clean arms and persistent queue on cap-limited controls. The page records both phases and does not use the whole-cell maximum as a clean-capacity gate.
