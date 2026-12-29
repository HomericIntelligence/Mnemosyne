---
name: planning-performance-targets-need-baseline
license: BSD-3-Clause
description: "Ground cache and performance targets in a measured baseline. Use when an implementation plan, success criteria, or rollout gate states hit-rate, latency, throughput, or source-load numbers before measuring the workload."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: unverified
tags:
  - planning
  - performance-targets
  - cache
  - baseline
  - success-criteria
  - hit-rate
  - reuse-shape
  - rollout-gate
---

# Ground Performance Targets in a Measured Baseline

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Prevent an implementation plan from presenting arbitrary performance numbers as measured success criteria or rollout gates. |
| **Outcome** | Planning rule from a plan-only session. A cache-layer plan stated 85% hit rate, 60% p99 latency reduction, and 70% source-query-rate reduction before any traffic baseline or reuse measurement. Those numbers were hypotheses, not evidence. |

## When to Use

- An implementation plan adds a cache layer or another performance change and lists numeric hit-rate, latency, throughput, or source-load targets.
- A Success Criteria or Verification section sets fixed percentage thresholds before a baseline measurement.
- A rollout or canary gate compares a metric to a number that has no measured baseline.
- A reviewer must classify a target as measured evidence or as a hypothesis.
- A cache plan sets a hit-rate goal without a measured repeat rate for cacheable keys.

## Verified Workflow

> **Proposed Workflow.** This lesson comes from a plan-only session. No cache layer, traffic sample, or benchmark was measured.

### Quick Reference

```text
For each numeric target, record one source:
  measured               value from a baseline run on representative workload
  external_requirement   value from an owner or contract, not from this workload
  hypothesis             value not measured yet; name the measurement that resolves it

Cache bounds:
  hit_rate_target <= measured repeat rate of cacheable requests (weighted by traffic)
  projected_source_load = baseline_source_load * (1 - measured_hit_rate)
```

### Suggested Approach

1. Mark the source of each numeric target as measured, external requirement, or hypothesis.
2. Add a baseline step before implementation or before the rollout gate. For a cache, measure the share of requests that repeat a cacheable key over a representative window, the current p50 and p99 latency, and the source query rate. Record the staleness tolerance and invalidation delay for each resource.
3. Bound a hit-rate target by the measured repeat rate. A cache cannot hit a key that the workload does not repeat. Derive latency and source-load targets from the baseline and the measured hit rate.
4. If no baseline exists at plan time, keep each target as a hypothesis with the exact measurement that resolves it. Do not put a hypothesis in a pass/fail gate.
5. Keep correctness criteria separate from performance targets. A gate such as "no stale read after an invalidation test" needs a test case, not a baseline. Do not copy generic percentages between services.
6. After the baseline or canary measurement, replace the hypothesis with the measured value. Compare the canary against the measured baseline, not against a fixed generic threshold.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | ------------- |
| Fixed cache targets in Success Criteria | Stated 85% hit rate, 60% p99 latency reduction, and 70% source-query-rate reduction for a new API cache with no traffic sample | The numbers look measured but come from general expectation. A low-reuse workload can never reach 85%, and a healthy rollout can fail the gate. | Measure repeat rate, latency, and source load first. Label plan-time numbers as hypotheses. |
| Fixed load-test thresholds before a baseline run | Put p99 below 200 ms and hit rate above 0.85 in the first load-test script | The thresholds had no baseline, so the test could not separate the cache effect from arbitrary target choice. | Derive pass thresholds from a measured baseline or compare the canary with the baseline. |
| Treated a hit-rate goal as a property of the cache design | Chose cache tiers and TTL values to reach the goal without checking key reuse | Hit rate depends on traffic reuse. The same design gets a different hit rate on different workloads. | Tie the target to the measured reuse shape. See cache-tier-verdict-depends-on-reuse-shape. |

## Results & Parameters

### Configuration

```yaml
target_source: [measured, external_requirement, hypothesis]
cache_hit_rate_ceiling: measured_repeat_rate
baseline_metrics: [repeat_rate, p50_latency, p99_latency, source_query_rate]
gate_input: measured_baseline
```

### Expected Output

- Each performance target names a baseline source, or a hypothesis label and its resolving measurement.
- The verification plan starts with a baseline measurement task before any pass/fail threshold.
- No hit-rate target exceeds the measured repeat rate.
- Correctness gates stay independent of performance baselines.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Planning-only API caching plan | A six-section implementation plan for a Python API cache layer; no code, traffic sample, or benchmark was executed | Plan-only lesson. See [notes](planning-performance-targets-need-baseline.notes.md). |

## References

- [cache-tier-verdict-depends-on-reuse-shape](cache-tier-verdict-depends-on-reuse-shape.md)
- [planning-pr-body-numeric-claims-source-derived](planning-pr-body-numeric-claims-source-derived.md)
- [github-graphql-read-cache-mutation-invalidation](github-graphql-read-cache-mutation-invalidation.md)
