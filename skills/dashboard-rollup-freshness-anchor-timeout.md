---
name: dashboard-rollup-freshness-anchor-timeout
description: "Fix a dashboard rollup query timeout when a latest-report anchor is recomputed per row. Use when: (1) a time-series panel fails with a statement timeout, (2) the query finds the newest bucket with a correlated MAX subquery, or (3) rollup filters lack a matching composite index."
category: optimization
date: 2026-12-11
version: "1.0.0"
user-invocable: false
tags:
  - postgres
  - dashboard
  - grafana
  - rollup
  - query-performance
  - statement-timeout
  - sql
  - index
---

# Dashboard Rollup Freshness Anchor Timeout

**Supporting details:** [notes](./dashboard-rollup-freshness-anchor-timeout.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-11 |
| **Objective** | Keep a read-only dashboard panel under its statement timeout by removing a repeated freshness-anchor scan and adding a matching rollup index. |
| **Outcome** | Successful. The panel query computes one anchor per grouping key and uses a composite index. The reported freshness semantics stay the same. |

## When to Use

- A time-series dashboard panel fails with `ERROR: canceling statement due to query timeout (SQLSTATE 57014)` or another statement timeout.
- The panel reads a rollup table with time buckets, a tenant or cluster key, and one or more row-level keys such as model, job, or host.
- The query selects rows that reported within a freshness window of the newest report, such as `last_ts >= newest_ts - interval '2 minutes'`.
- The query computes that newest report with a correlated scalar subquery, for example a `MAX(bucket_ts)` subquery that runs for each scoped row.
- The rollup table has a primary key that starts with the time bucket, but no index that matches the dashboard filter order, such as `(tenant_key, bucket_ts)`.
- You must preserve the original freshness rule, row selection, alias resolution, and final aggregation.

## Verified Workflow

### Quick Reference

Replace a per-row freshness anchor with one anchor per grouping key, then join the anchor to scoped rows.

```sql
-- Slow shape: the subquery can run for each scoped row.
SELECT scoped.*
FROM rollup AS scoped
WHERE scoped.last_ts >= (
  SELECT MAX(newest.bucket_ts)
  FROM rollup AS newest
  WHERE <time filter>
    AND newest.tenant_key = scoped.tenant_key
)
  AND <row filters>;

-- Fast shape: compute the anchor once per grouping key.
WITH anchor AS (
  SELECT tenant_key, MAX(bucket_ts) AS newest_ts
  FROM rollup
  WHERE <time filter>
  GROUP BY tenant_key
)
SELECT scoped.*
FROM rollup AS scoped
JOIN anchor
  ON anchor.tenant_key = scoped.tenant_key
WHERE scoped.last_ts >= anchor.newest_ts - interval '2 minutes'
  AND <row filters>;
```

Add an index that matches the dashboard filter order. Build it concurrently on a live database before the migration runs, so the migration can no-op.

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS rollup_tenant_bucket_idx
  ON rollup (tenant_key, bucket_ts);
```

### Suggested Approach

1. **Confirm the failing statement.** Save the panel error, the exact SQL, the time range, and the dashboard variables. Run `EXPLAIN` on the statement. If the query is read-only and safe to execute, use `EXPLAIN (ANALYZE, BUFFERS)` under a read-only role. Look for repeated `MAX`, repeated sequential scans, or a subplan that runs per row.
2. **Separate anchor filters from row filters.** The anchor usually depends only on the time range and the grouping key, such as tenant or cluster. It must not depend on row-level filters such as model or job, unless the product contract says the anchor is row-scoped.
3. **Rewrite the anchor as one grouped query.** Use a CTE or subquery that groups by the anchor key and computes `MAX(bucket_ts)` once. Join it to the scoped rows. Keep the original freshness window, `DISTINCT ON` choice, alias resolution, and aggregation.
4. **Match the index to the filter order.** Add a composite index such as `(tenant_key, bucket_ts)` when the query filters by tenant and time. If the primary key starts with the time bucket, it does not serve a tenant-plus-time scan well.
5. **Build live indexes safely.** On a live PostgreSQL database, run `CREATE INDEX CONCURRENTLY` outside a transaction before the migration. Then let the migration use `CREATE INDEX IF NOT EXISTS` as a no-op. Do not block writes with a plain index build during a deploy.
6. **Test the semantic boundary.** Add a behavior test where a newer cluster row exists and an older row is selected through a row-level filter. Assert that the anchor ignores the row-level filter and excludes the old row when the contract says the anchor is cluster-wide.
7. **Do not raise the timeout first.** A larger timeout can hide a repeated scan. Raise it only after the query shape and indexes are optimal, or when the owner accepts the latency.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Raise the statement timeout | Increased the read-only database timeout for the panel. | The query still repeated the freshness scan for each scoped row. A larger timeout only delayed the same cost. | Fix query shape and index order before changing a timeout. |
| Add an index only | Added a composite index but kept the correlated `MAX` subquery. | The planner could still evaluate the subquery per row, and the repeated scan remained the main cost. | The rewrite and the index solve different parts of the same timeout. |
| Include row filters in the anchor | Applied model or job filters to the newest-report calculation. | The freshness anchor changed meaning and could drop a whole group that had a newer cluster-level report. | Keep anchor filters at the grouping level unless the contract requires row-scoped freshness. |

## Results & Parameters

### Configuration

```yaml
anchor:
  group_by: [tenant_key]
  filters: [time_range]
  excludes_from_anchor: [row_level_filters]
freshness_window: 2 minutes
index:
  table: rollup
  columns: [tenant_key, bucket_ts]
  build: create_index_concurrently_before_migration
```

### Expected Output

- The panel query stays under the read-only statement timeout.
- The plan shows one anchor calculation per grouping key, not one per scoped row.
- The rollup scan uses the composite tenant-plus-time index for the dashboard range.
- The reported values match the original freshness, alias, and aggregation rules.
- A behavior test proves that row-level filters do not move a cluster-wide freshness anchor.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A read-only model-serving dashboard | One capacity panel over five-minute rollup tables timed out under an 8-second read-only statement timeout. | The fix replaced a correlated per-row `MAX` anchor with one cluster-wide CTE and added `(cluster, ts_bucket)` indexes. See [notes](./dashboard-rollup-freshness-anchor-timeout.notes.md). |

## References

- [Dashboard legend keeps an old value after a series stops](dashboard-legend-last-value-stale-after-series-stops.md) — a different dashboard rollup fault: stale last values, not query timeout.
- [Idle service stall from a database lock and an exhausted pool](db-lock-pool-exhaustion-idle-service-stall.md) — a different database stall: lock and pool exhaustion, not read-only panel query shape.
- [Rollup row suppression for a retired entity](rollup-row-suppression-retired-entity.md) — a writer-side rollup rule, not a query-performance rule.
