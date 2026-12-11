# Dashboard Rollup Freshness Anchor Timeout — Notes

This note keeps the source evidence general. It has no repository names, issue numbers,
paths, hostnames, or account identifiers.

## Source evidence

A read-only dashboard panel over PostgreSQL rollup tables failed with:

```text
ERROR: canceling statement due to query timeout (SQLSTATE 57014)
```

The failing capacity panel used a freshness rule: include rows whose latest report is
within two minutes of the newest report for the cluster. The query computed the newest
report with a correlated scalar subquery:

```sql
WHERE last_ts >= (
  SELECT MAX(newest.last_ts)
  FROM capacity_rollup AS newest
  WHERE <time filter>
    AND newest.cluster = scoped.cluster
)
```

The rollup table primary key started with the time bucket. The only secondary index
covered model plus time. No index covered cluster plus time, which is the dashboard
filter order.

## Change shape

The fix replaced the per-row correlated anchor with one cluster-wide CTE:

```sql
WITH cluster_newest AS (
  SELECT cluster, MAX(ts_bucket) AS last_ts
  FROM capacity_rollup
  WHERE <time filter>
    AND cluster = ANY(<selected clusters>)
  GROUP BY cluster
)
```

The CTE used only the time filter and cluster filter. It did not use the model or alias
filter, because the freshness anchor is cluster-wide. The query then joined the anchor to
the scoped rows and kept the original two-minute window, `DISTINCT ON` choice, alias
resolution, and final aggregation.

The schema change added composite indexes:

```sql
CREATE INDEX IF NOT EXISTS queue_rollup_cluster_ts_idx
  ON queue_rollup (cluster, ts_bucket);

CREATE INDEX IF NOT EXISTS capacity_rollup_cluster_ts_idx
  ON capacity_rollup (cluster, ts_bucket);
```

The migration note said to build the indexes with `CONCURRENTLY` on a live production
database first. The migration then no-ops with `IF NOT EXISTS`.

## Behavior test

The behavior test inserted a newer row and an older row for the same cluster. It selected
only the older row through a row-level model filter. The expected result was no rows,
because the cluster-wide anchor ignored the model filter and excluded the old row.

## Verification limits

- The panel timeout was observed through the dashboard error.
- No production `EXPLAIN` plan was captured before the fix. The evidence was the query
  shape, the schema index inventory, and the behavior test.
- Static dashboard and migration tests passed.
- The live PostgreSQL behavior test was added, but it was skipped in the local environment
  because the pinned database test service was unavailable.
