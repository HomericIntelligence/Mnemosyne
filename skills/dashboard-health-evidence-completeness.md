---
name: dashboard-health-evidence-completeness
description: "Derive dashboard health states from complete evidence, and show absent, paginated, or truncated input as unknown or incomplete rather than good or zero. Use when: (1) a health tile, summary, or status combines SQL aggregates or joined rollups, (2) an aggregate query can return a row when no source rows exist, (3) health is computed from a limited or paginated display query, (4) a row or association cap can truncate evidence, (5) expected stages or clusters need a row when they have no telemetry, or (6) freshness-window tests pass locally but fail in long test jobs."
category: debugging
date: 2026-12-21
version: "1.0.0"
user-invocable: false
tags: [dashboard, health, evidence, aggregate, missing-data, unknown, pagination, truncation, sentinel, pipeline, freshness, sql, testing]
---

# Dashboard Health Evidence Completeness

**Supporting details:** [notes](./dashboard-health-evidence-completeness.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-21 |
| **Objective** | Keep a dashboard health state from reporting good or zero when required evidence is absent, hidden by pagination, truncated, or missing from an expected row set. |
| **Outcome** | Successful. Health classification requires explicit evidence flags, treats absent or incomplete input as unknown, and has behavior tests for each missing-evidence branch. |

## When to Use

- A dashboard health tile, summary row, or status field combines SQL aggregates, joins, or several telemetry panels.
- An aggregate query has no `GROUP BY` and can return one row with null sums or zero counts when the source is empty.
- Health is calculated from the same limited list that renders a page or tab.
- A bounded query uses `LIMIT`, a row cap, or an association cap, and overflow must not look healthy.
- A status table expects one row for each stage, cluster, or group, including groups that have no telemetry.
- A freshness-window test passes locally but becomes stale in a long test job.

## Verified Workflow

### Quick Reference

```sql
-- Presence comes from source rows, not from the aggregate output row.
SELECT count(*) > 0 AS evidence_present,
       count(*) FILTER (WHERE state = 'good') AS good_count
FROM health_source;

-- Record presence and missingness from source rows before SUM or MAX.
SELECT coalesce(bool_or(source.last_ts IS NOT NULL), false) AS source_present,
       coalesce(bool_or(source.ready IS NULL OR source.desired IS NULL), true)
           AS missing_required
FROM health_source AS source;
```

```python
# Fetch one extra sentinel row. Detect overflow, then slice before render or statistics.
raw_rows = await query(..., limit=cap + 1)
truncated = len(raw_rows) > cap
rows = raw_rows[:cap]
state = classify(rows, truncated=truncated)   # truncated input becomes Unknown
```

Rules:

- Get `evidence_present` from source rows with `EXISTS` or `count(*) > 0`. Do not treat the aggregate result row as proof that evidence exists.
- Compute `*_present` and `missing_required` flags from source nullness before `SUM`, `MAX`, or `coalesce`.
- Compute health from complete required evidence, not from a paginated display slice. If a cap is reached, return `Unknown` or an explicit incomplete state.
- Query `cap + 1` rows, compare the length with `cap`, and remove the sentinel row before rendering, percentiles, or statistics.
- Start stage grids from expected keys and `LEFT JOIN` telemetry. Mark missing joined rows with `evidence_present = false`.
- Create "fresh" test timestamps inside each test or inject a clock. Do not freeze them at module import.

### Suggested Approach

1. **List the required evidence for each health state.** For each health tile or summary, name the source panels and required fields. Decide which conditions mean `Unknown` (no row, no evidence, or incomplete input), `Degraded` (row present but required fields are missing or a threshold is crossed), `Down` (stale telemetry or no ready members as defined by the contract), and `Good` (complete fresh evidence within thresholds).

2. **Make absence explicit in SQL.** A scalar aggregate with no `GROUP BY` returns one row even when the input has zero rows: sums are `NULL`, filtered counts are zero, and any boolean aggregate is `NULL`. Add `evidence_present` with `EXISTS` or `count(*) > 0` over the source rows. When a query unions several sources, add a presence flag for each source, such as `source.last_ts IS NOT NULL`. Check the flags before you derive the state. An empty result must show `Unknown` or no evidence, not `Good` and not a zero good count.

3. **Record missingness before you aggregate.** Do not `coalesce` or `SUM` a required counter before you record that it is absent. `0` ready replicas and a `NULL` ready count have different meanings. Compute `missing_required` from source rows, for example with `bool_or(required_value IS NULL)`, and check it before ratio or threshold rules. A fresh row with a missing required source becomes `Degraded` or `Unknown` with a missing-telemetry reason. Do not let it fall through to `Good` or compare `0` of `0` as healthy.

4. **Separate health input from display pagination.** A page query with `LIMIT page_size` returns only visible rows. Do not compute the health of an entity from that first page. Use a separate aggregate query, or pass the complete required rows to the classifier before you slice them for display. If a cap can still cut required evidence, mark the result `Unknown` with an incomplete-evidence reason. Hidden rows must be able to change the health result.

5. **Use a sentinel row for bounded queries.** A query limited to exactly `cap` rows cannot tell an exact fit from overflow. Request `LIMIT cap + 1`. Set `truncated = len(raw_rows) > cap`, and slice to `raw_rows[:cap]` before rendering and before any percentile, average, or count. The sentinel is evidence that the result was cut; it is not data. Pass the truncation flag into the classifier so truncated input becomes `Unknown`. Add a behavior test with `cap + 1` rows: assert the truncation notice, assert the state is `Unknown`, and assert the sentinel does not appear in the page or statistics.

6. **Build expected rows instead of observed-only rows.** For a pipeline, stage grid, or cluster matrix, start with the expected keys such as `cluster CROSS JOIN stage` and `LEFT JOIN` each telemetry source. Set `evidence_present` from whether the joined source row exists, and `missing_required` from required fields that are null. A stage or cluster with no telemetry stays in the output and reports `Unknown` with a no-evidence reason. Do not drop it or show null counters as healthy. Apply the row cap to this grid too; a capped grid cannot report `Good`.

7. **Combine states without hiding `Unknown`.** Use one state vocabulary and one severity order. `Unknown` must dominate `Good` when states are combined, and no list of healthy members can erase an unknown member. Preserve distinct reasons for stale telemetry, missing required telemetry, and absent evidence so an operator can tell them apart.

8. **Test each evidence branch with fresh timestamps.** Use behavior tests for empty input, a present row with a missing required source, a capped result, and an expected row with no telemetry. When a classifier uses a freshness window, compute the "fresh" timestamp inside each test or pass a fixed `now` into the classifier. Create stale fixtures with an explicit old timestamp. Do not use a module-level timestamp for "fresh" data. It can pass a short local run and cross the freshness window in a long test shard.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Count aggregate rows as presence | Treated any returned aggregate row as proof that evidence existed. | A scalar aggregate without `GROUP BY` returns one row for an empty input. Null sums and zero filtered counts looked like `Good` or zero activity. | Compute `evidence_present` from source rows and classify absent evidence as `Unknown`. |
| Sum before checking missingness | Coalesced or summed required counters, then tried to infer missing fields from the totals. | Missing values became `0` and could not be separated from real zero counts. | Record presence and `missing_required` flags before `SUM`, `MAX`, or `coalesce`. |
| Reuse the display page for health | Passed the first visible page of rows into the health classifier. | Hidden or paginated rows did not affect health, so partial visible evidence could report a healthy state. | Use complete required evidence for health, or mark capped input `Unknown`. |
| Cap exactly at the display size | Selected `LIMIT cap` rows and did not separate overflow detection from rendering. | An exact fit and an overflow looked the same. When a sentinel row was left in the list it distorted percentiles and summary statistics. | Query `cap + 1`, detect overflow, and slice the sentinel before rendering or statistics. |
| Build stage rows from observed telemetry | Derived pipeline rows only from telemetry sources that returned rows. | A cluster or stage with no telemetry disappeared from the table instead of showing missing evidence. | Cross join expected keys, left join telemetry, and set `evidence_present = false` for absent rows. |
| Freeze fresh timestamps at import | Set a module-level `NOW` value at test module import. | Focused local tests passed, but long test shards aged fixtures past the freshness window and displayed stale states. | Create current time per test or inject the clock into the classifier; test stale values explicitly. |

## Results & Parameters

### Configuration

```yaml
health_states:
  good: complete fresh evidence within thresholds
  unknown: no row, evidence_present false, truncated input, incomplete input, or no observation time
  degraded: row present with required telemetry missing or a warning threshold crossed
  down: row present and stale, or all observed members down
presence:
  aggregate_flag: count(*) > 0 or EXISTS over source rows
  source_flags: source.last_ts IS NOT NULL for each joined source
  missing_flag: bool_or(required_value IS NULL) before SUM or MAX
bounds:
  query_limit: cap + 1
  truncation_test: len(raw_rows) > cap
  slice_before: render, percentile, average, count
  truncated_state: Unknown
expected_rows:
  grid: expected stage keys CROSS JOIN expected cluster keys
  join: LEFT JOIN telemetry
  evidence_flag: joined telemetry row exists
```

### Expected Output

- Empty or absent evidence shows `Unknown` or a no-evidence state. It never shows `Good` or a zero good count.
- A fresh row with a missing required field shows `Degraded` with a missing-telemetry reason, not `Good` or `0 of 0`.
- A capped or truncated result shows an incomplete-result notice and an `Unknown` state. The sentinel row does not appear in the page, aggregates, or percentiles.
- Every expected stage or cluster appears in the grid. A row with no telemetry shows `Unknown` with a no-evidence reason.
- Freshness tests compute current time per test or inject the clock. The stale branch uses an explicit old timestamp.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Generalized | Multi-panel operations dashboard redesign | Overview tiles, detail panels, and stage rows use explicit presence flags, truncation detection, and expected-row grids. See [notes](./dashboard-health-evidence-completeness.notes.md). |

## References

- [Dashboard rollup freshness anchor timeout](dashboard-rollup-freshness-anchor-timeout.md) — query performance for a freshness anchor, not missing-evidence classification.
- [Dashboard legend keeps an old value after a series stops](dashboard-legend-last-value-stale-after-series-stops.md) — zero-fill for a stopped series, not absent or truncated health evidence.
- [Aggregate health degraded by retired member records](aggregate-health-degraded-by-retired-member-records.md) — retained retired records poisoning aggregate state, not absent or partial evidence.
