# Notes: dashboard-health-evidence-completeness

Supporting evidence for the main skill. Generalized from one operations dashboard redesign; no host, repository, issue, path, or product identifiers.

## Source evidence

The dashboard had overview health tiles, entity detail views, and a per-stage pipeline table. Health states were `Good`, `Degraded`, `Down`, and `Unknown`. The freshness window was 120 seconds. The work added explicit presence and missingness flags, bounded query handling, expected-row grids, and behavior tests for absent evidence.

## Aggregate rows and presence flags

- A scalar aggregate query with no `GROUP BY` returns one row for zero matching input. Its sums are `NULL` and its filtered counts are zero. A returned aggregate row therefore did not prove that telemetry existed.
- The overview fleet, replica-health, machine-health, and pipeline queries exposed explicit `evidence_present` booleans. Empty-data tests asserted `evidence_present = false` and an `Unknown` or no-evidence result.
- Per-entity presence came from source records. Replica rows started from the union of observed replica keys and used left joins. Flags such as `load_present`, `resource_present`, `gpu_present`, and `queue_present` came from source timestamps or row presence. Missing required sources set `missing_required` even when the primary row existed.
- Capacity aggregation recorded missing counts with `bool_or(ready IS NULL OR desired IS NULL) AS capacity_counts_missing` over the source rows. It did not infer missing counts from a summed value.
- Pipeline rows set `evidence_present` from the joined stage source key and `missing_required` from required fields for that stage. An absent source row was distinct from a present row with null fields.

## Pagination, caps, and sentinel rows

- Bounded queries requested one extra row. Page caps of 100 used `LIMIT 101`; pipeline and larger panels used the same `cap + 1` pattern. Handlers compared the raw row count with the cap, sliced the display rows to the cap, and set a `truncated` flag when the extra row existed.
- Health classifiers accepted a truncation flag. Truncated input returned `Unknown` or an incomplete-evidence reason. A truncated capacity row set did not report `Good`.
- One entity detail view marked truncated replica evidence as `Unknown` instead of classifying only the visible replicas. A cluster detail view passed the complete capacity result and its truncation flag into the health classifier.
- A behavior test returned over-cap capacity rows and latency rows. It asserted both truncation notices and asserted that the extra sentinel record did not appear in the rendered page. This caught a path where the sentinel row entered rendering and summary calculations.

## Expected stage rows

The pipeline query began from the expected cluster and stage dimensions, then left joined each stage source. For a cluster that had only one telemetry source, the other stages still returned rows with `evidence_present = false`. Those stages reported `Unknown` with a no-evidence reason instead of disappearing or showing null counters as healthy.

## Freshness test timestamps

Two dashboard test modules defined a module-level timestamp at import time. The 120-second freshness window made those fresh-looking fixtures stale in long continuous-integration shards, even though focused local runs passed. The fix computed a current timestamp inside each test and kept stale cases on explicit old timestamps. Classifier functions also accepted an explicit `now` value, which made threshold tests deterministic.

## Verification limits

- Behavior evidence came from unit tests with synthetic telemetry and database query tests. No live production dashboard load test is claimed.
- The source implementation used the described patterns across several panels. This generalization does not claim that every possible dashboard panel was audited.
