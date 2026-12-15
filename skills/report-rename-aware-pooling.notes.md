# Notes: report-rename-aware-pooling

Supporting detail for [report-rename-aware-pooling.md](./report-rename-aware-pooling.md).

## Source case

A weekly telemetry report was collected for a seven-day window. During that window, several
entities were admitted under new visible labels while rows from the days before the change still
carried the old label. The report had to show one series per entity and a comparison column for the
prior week.

## Duplicate detection

Group the collected rows by bucket and entity after the label mapping. The transition buckets show
one group with more than one row:

```sql
-- Illustrative shape only; adapt the columns to the collector schema.
SELECT bucket, entity, COUNT(*) AS rows
FROM availability
GROUP BY bucket, entity
HAVING COUNT(*) > 1;
```

The same check applies to traffic, queue, replica, and cache tables. In the source case, one
availability ratio moved from 80.63 percent as a mean of rows to 88.66 percent when recomputed as
`sum(ready_buckets) / sum(total_buckets)`. The mean was wrong because the transition day had two
partial rows with different sample counts.

## Why the weighting matters

A row percentage `p_i = ready_i / total_i` has weight `total_i`. The pooled ratio is
`sum(ready_i) / sum(total_i)`, which equals `sum(p_i * total_i) / sum(total_i)`. A plain mean of
`p_i` applies weight 1 to every row, so a short partial row counts as much as a full day.

The same rule holds for a hit rate (`cached / (computed + cached)`), an error rate, and a
throughput that divides passes by forward seconds.

## Additive versus ratio

- Additive: request counts, error counts, token counts, byte counts. Sum after mapping.
- Ratio: availability, hit rate, success rate, error rate, throughput. Sum the denominator and the
  numerator, then divide.
- Coverage: count unique dates. A pooled series with duplicate rows reports more days than exist.

## Reporting the rename

The published prior column is a historical record. Rewriting its label breaks reconciliation with
the earlier report. The source case kept the prior column as published and added the current column
under the current label, plus one paragraph and a short table that named each old and new label.
The report also stated the pooling rule in its method note.

## Validation evidence

- The final availability table recomputed every row from counts; the sampled-day counts were
  recounted on unique dates.
- An old-label sweep over the report body, tables, and figure manifests found the old spelling only
  in the rename statement and the prior column.
- The published PDF was regenerated from the corrected source file, and its PII scan passed.