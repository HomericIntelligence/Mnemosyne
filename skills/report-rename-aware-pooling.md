---
name: report-rename-aware-pooling
description: "Pool a report time series under one entity ID after a rename. Use when the collected window holds both the old and the new label, a ratio metric drifts after the merge, or a comparison table must keep the label that the prior period published."
category: tooling
date: "2026-12-12"
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [reporting, rename, alias, pooling, ratio-metric, weighted-average, duplicate-rows, comparison-table, published-history]
---

# Report: Pool Renamed Entities Without Corrupting Ratios

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-12 |
| **Objective** | Keep one entity's history in one series after its label changes, and keep every ratio metric and every published comparison column correct. |
| **Outcome** | Operational. A report window contained both the old and the new label for several entities. Pooling the rows exposed duplicate transition buckets, and a mean of the merged percentage rows disagreed with the ratio recomputed from its counts. |

## When to Use

- A collected window holds both an old label and a new label for the same entity, because a rename or a visible-ID change happened mid-window.
- Additive metrics (counts, tokens, bytes) are stored per label and must merge into one series.
- A ratio metric (availability, hit rate, throughput) is stored as a percentage per entity and time bucket, and rows must merge.
- A comparison table needs the prior period's column, and that period published the old label.
- Figures and tables must show one label per entity, not one line per historical spelling.

## Verified Workflow

### Quick Reference

```bash
# 1. Map every historical label to one current label from the identity record.
# 2. Sum additive metrics after the mapping.
# 3. Recompute ratio metrics from their counts, then divide:
#      availability = 100 * sum(ready_buckets) / sum(total_buckets)
#      hit_rate     = 100 * sum(cached) / sum(computed + cached)
# 4. Count unique (period, entity) dates for coverage, not rows.
# 5. Keep the prior period's column under the label that period published.
```

### Suggested Approach

1. Build the alias map from the identity record that resolves the served label, not from spelling similarity. A punctuation change between two spellings can be a legacy alias that still routes, and a label that only looks similar can be a different pool with its own record.
2. Rewrite the label in every series and every reference table: time series, availability and health rows, queue rows, replica rows, and figure inputs. Keep the mapping in one place and log it.
3. Detect duplicate `(bucket, entity)` rows after the mapping. On a transition day one pool can report two partial rows, one per old and new label. Keep both rows for additive metrics. For ratio metrics, sum their counts instead of averaging their percentages.
4. Do not drop a row only because its bucket repeats. Two rows can be two real pools that now share one visible label. Sum their counts and state the pool count in the report.
5. Recompute each ratio from numerator and denominator sums. A mean of per-row percentages gives every row equal weight, although row sample counts differ and a transition day can hold two rows.
6. Use unique dates for coverage statements such as "sampled days" or "days with data". A pooled series otherwise reports more days than the window has.
7. Keep the prior comparison column exactly as published, under its published label. Add the current column under the current label, and state the rename once, in prose or a small rename table. A rewritten prior column cannot be reconciled with the earlier report.
8. Sweep the outputs for old labels. The figures and the tables must show one label per entity. State the pooling rule in the report's method note, and remove any figure whose pooled series becomes too noisy to read.

Continue when the identity record is incomplete: pool only the labels that the record confirms, list the unconfirmed labels, and say in the report that they stay separate. Continue when the transition day has no duplicate rows: the mapping is still needed for stable figures.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Average the merged percentage rows | Took the mean of the per-row percentages after mapping the labels. | A transition day carried two partial rows, so the day got double weight. The mean differed from the ratio recomputed from counts by several points. | Recompute a ratio from `sum(numerator) / sum(denominator)`. |
| Sum the percentage rows | Added the merged percentage rows. | A percentage is not additive; the result exceeded 100 percent. | Sum counts, then divide. |
| Map only the time series | Rewrote the traffic series and left the health, queue, and replica tables alone. | One entity appeared twice in the availability table, and the replica count doubled. | Rewrite the label in every table that the report reads. |
| Pool by spelling similarity | Merged every label that looked like a variation of the current name. | A shape or engine suffix marked a different pool with its own record; its history moved into the wrong series. | Confirm each alias against the identity record that resolves the served label. |
| Publish the prior column under the new label | Relabelled the prior period to the current name. | The prior number could not be reconciled with the earlier published report. | Keep the published label in the prior column and note the rename in the body. |
| Trust the row count as day count | Counted rows for the coverage sentence. | The pooled series reported more sampled days than the window has. | Count unique dates. |

## Results & Parameters

### Configuration

```yaml
alias_map: one direction, from the identity record
additive_metrics: [requests, errors, prompt_tokens, completion_tokens, bytes]
ratio_metrics:
  availability: 100 * sum(ready_buckets) / sum(total_buckets)
  hit_rate: 100 * sum(cached) / sum(computed + cached)
coverage: count unique (cluster, date) pairs
prior_period: keep the label published at that time
duplicate_rows: keep for additive metrics; sum counts for ratios
```

### Expected Output

- One row and one line per entity in every table and figure.
- Ratio metrics recomputed from counts, with no mean of percentages.
- A comparison table whose prior column keeps its published label, with the rename stated once in the body.
- A coverage sentence that counts unique dates.
- An old-label sweep that finds the old spelling only in the rename statement and the historical column.

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| An operations telemetry report | A seven-day window in which several served IDs were renamed | Transition-day duplicate rows in the traffic, health, queue, and replica tables; ratios recomputed from counts |

## References

- [Report metric: consume the number before trusting it](report-metric-consume-before-trusting.md)
- [Weekly report: hand-correct it before publication](weekly-report-hand-correction.md)
- [Canonical visible naming](canonical-visible-naming.md)