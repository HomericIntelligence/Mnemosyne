# Notes: Ground Performance Targets in a Measured Baseline

Privacy-safe supporting evidence for
[planning-performance-targets-need-baseline](planning-performance-targets-need-baseline.md).

## Source lesson scope

The source task was a plan-only request: write a six-section implementation plan
(Problem, Design, Files, Steps, Risks, Verification) for adding a caching layer to
a Python API. No repository was supplied. No code was written, executed, or
benchmarked.

## Targets stated in the plan without a baseline

The plan's Problem section listed these success criteria before any traffic
measurement:

| Target | Stated value | Baseline supplied |
| ------ | ------------ | ----------------- |
| Cache hit rate on read-heavy endpoints | 85% or more | None |
| p99 latency reduction | 60% or more | None |
| Database QPS reduction | 70% or more | None |
| Cache staleness window | At most the configured TTL (5 min default) | None |
| Data inconsistency bugs in 30 days | 0 | None |

The Verification section repeated the pattern with a load-test script that set a
p99 threshold of 200 ms at 500 virtual users and a hit-rate threshold above 0.85.
The plan had no task to measure repeat rate, current latency, or current source
query rate before those thresholds.

## Why the values are hypotheses

A cache hit requires a request for a key that is requested again within the TTL
and is still resident. The repeat rate of cacheable requests is therefore an
upper bound on the hit rate. The plan did not measure that repeat rate, so the
85% target has no evidence, and a workload with low reuse cannot reach it.

Latency and source-load gains follow from the hit rate and the cost of a cache
lookup. The plan did not measure the baseline latency or the source query rate,
so its percentage targets have no derivation.

## Baseline facts a future plan should collect

1. Per endpoint, log the cache key for each request over a representative window.
   Count requests per key. Compute the repeat rate as the share of requests for
   keys seen more than once in the window, weighted by endpoint traffic.
2. Record p50 and p99 latency for each cacheable endpoint before the cache exists.
3. Record the source query rate, source CPU, or external-call rate before the
   cache exists.
4. Record the allowed staleness and the maximum acceptable invalidation delay for
   each resource. Correctness tests use these values, not a hit-rate baseline.
5. After measurement, cap the hit-rate target at the repeat rate and calculate
   projected source load as baseline source load multiplied by one minus the
   measured hit rate.

## Verification status

This is a planning-only lesson. The learning workflow validated the skill file
with the repository checks and recorded the results in the PR. No cache target
was measured, and the skill keeps `verification: unverified`.
