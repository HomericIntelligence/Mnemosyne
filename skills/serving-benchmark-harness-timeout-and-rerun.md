---
name: serving-benchmark-harness-timeout-and-rerun
description: "Prevent serving benchmark failure from a fixed client-side request timeout by estimating end-to-end latency before submission, preserving partial evidence, and rerunning with a larger explicit timeout. Use when: (1) a multi-concurrency or high-output serving benchmark may outlive a harness per-request timeout, (2) requests abort at exactly the same wall-clock second while the server is still progressing, or (3) partial throughput is about to be treated as a concurrency measurement."
category: optimization
date: 2026-12-25
version: "1.0.0"
user-invocable: false
tags: ["benchmarking", "serving", "concurrency", "timeout", "rerun", "long-context", "harness"]
---

# Serving Benchmark Request Timeout and Rerun

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-25 |
| **Objective** | Prevent a fixed client request timeout from turning an otherwise healthy long-running benchmark into a failed, partial measurement. |
| **Outcome** | Operational. A failed one-wave attempt was archived instead of re-labelled, rerun with an explicit client timeout, and produced exact-shape vLLM and SGLang results at 1,024 and 4,096/5,120 concurrency. |

## When to Use

- A multi-concurrency or high-output serving benchmark is expected to outlive a fixed harness request timeout.
- Requests abort at exactly the same wall-clock second as the harness limit while the server is still generating.
- Partial throughput and latency are about to be compared across concurrency levels.
- A campaign mixes protocol families, such as one-wave measured requests and a fixed measured/warmup protocol with many prompts.
- A previous benchmark fails at a suspicious timestamp and the engine log shows normal progress.

## Verified Workflow

### Quick Reference

```yaml
pre_submit:
  estimate_e2e: observed_token_latency * output_tokens + queue_wait + startup_margin
  client_timeout: at least estimate_e2e * 2
  protocol: explicit, e.g. [one_wave | fixed_warmup]
result_gate:
  completed: num_prompts
  exact_shape: true
  prompt_count: one_wave_count or fixed_protocol_count
failure_policy:
  partial_archive: true
  archive_location: attempt-N-failed/
  require_new_attempt: true
```

### Suggested Approach

1. Estimate per-request end-to-end latency before submission. Use the latest stable wave or a previous bounded run to estimate the decode portion, add the queue wait and startup margin, and set the client timeout to at least twice the estimate. Do not rely on the harness default.
2. Pick the client protocol explicitly. Declare whether the run uses one wave of `num_prompts == concurrency` or the fixed measured/warmup protocol. Do not mix the two silently.
3. Verify the client timeout before submitting by checking the harness code or wrapper. If the timeout is hard-coded in the pinned checkout, change it in a campaign wrapper or explicit configuration, not by editing the pinned dependency.
4. Run with exact-shape validation only. Mark the run failed when completed requests are below the expected count or when a metric is missing; archive the partial result and log under an attempt name such as `attempt1-failed/`.
5. Retry only after fixing the timeout or protocol. Treat a new attempt as a fresh measurement. Do not replace the total throughput, request count, or latency of the failed attempt with the rerun values; record both.
6. Keep timeout/protocol evidence in the result record. For a rerun, keep the failed artifact and record the client timeout used by both attempts.
7. Separate client timeout failure from engine, node, or resource failure. Preserve the harness artifact for client timeout, but do not reuse a partially failed server log as a reason that an engine cannot complete the shape.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Ran 1,024, 2,048, 4,096, and 5,120-concurrency 20K-input/80K-output jobs with a 6-hour pinned client timeout | The client aborted every unfinished request at 21,600 seconds. 356 of 1,024 requests completed, while the engine was still generating and the job failed. | The harness default was shorter than the queued end-to-end latency, not a server defect. | Estimate readiness and timeout from predicted latency before submission. Use an explicit timeout above the estimate and archive partial evidence. |
| Kept the default fixed measured/warmup protocol for very large concurrency | The protocol count would multiply the prompt count and become impractical. | Protocol was infeasible rather than correct. | Select a protocol that matches the shape and declare it in the record. |
| Did not archive failed partial results | Treating the partial run as a real result would be a false low-throughput signal. | The benchmark aborted because requests hit the client timeout after the server had already done work. | Archive `attempt1-failed/` and record it as unvalid; require a fresh exact-shape attempt. |

## Results & Parameters

### Configuration

```yaml
client_timeout:
  min_multiple_of_estimate: 2
  example: 72h  # for high-output one-wave campaigns
protocol:
  form: one_wave_or_fixed_warmup
  record: [one_wave, measured_warmup_protocol]
shape_gate:
  requests: num_prompts
  tokens: isl * prompts and osl * completed
report:
  include: [completed, duration, total_throughput, output_throughput, mean_e2e]
  never_count: [failed_requests, queued_requests]
```

### Expected Output

- A failure classification with its client timeout, engine progress, and exact-shape state.
- An archived partial result plus a fresh exact-shape result for every accepted arm.
- Tabled throughput, latency, and request counts for the successful attempt only.
- Recorded client timeout for both attempts.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Internal long-context serving campaign | One-wave 70K/80K-output jobs across two serving engines and several concurrency levels | Identifiers are withheld under the privacy rules. See [notes.md](../skills/serving-benchmark-harness-timeout-and-rerun.notes.md). |

## References

- [Technical English policy](../docs/asd-ste100.md)
- [Integrated-GPU long-context benchmark validity](integrated-gpu-long-context-benchmark-validity.md)
- [Inference benchmark warmup regime](inference-benchmark-warmup-regime.md)
- [Slurm-scheduled serving benchmark sweeps](slurm-scheduled-serving-benchmark-sweeps.md)
