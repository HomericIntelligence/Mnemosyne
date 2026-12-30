---
name: dashboard-selected-time-range-bounds-every-number
description: "Make each number on a dashboard count only the selected time range. Use when: (1) totals, leaders or shares do not change with the date range, or the user does not want cumulative numbers, (2) you change all-history SQL or running-total curves to in-range values, (3) Grafana SQL uses $__timeFrom() or $__timeTo() in UNION, DISTINCT or interval arithmetic."
category: debugging
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-ci
tags:
  - dashboard
  - time-range
  - cumulative
  - running-total
  - leaderboard
  - grafana
  - postgresql
  - sql
  - panel-sql-test
---

# Dashboard Selected Time Range Must Bound Every Number

**Supporting details:** [notes](./dashboard-selected-time-range-bounds-every-number.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | A selected date range limits every total, share, rank, curve and selector list. |
| **Outcome** | Successful. The SQL ran on PostgreSQL 17 and CI passed. It was not tried on a live dashboard server. |

## When to Use

- A user sets a date and the totals do not change, or says "not cumulative".
- A query has `time <= end` and no lower bound, or a curve adds earlier history as a baseline.
- A selector list uses a fixed look-back, but the panels use the selected range.
- Grafana SQL uses a time macro in a set operation or in arithmetic.

## Verified Workflow

### Quick Reference

```sql
-- Totals: both bounds, not "ts <= $__timeTo()"
WHERE $__timeFilter(ts)

-- Selector list: same table and range as the panels; refresh on range change
SELECT DISTINCT group_name FROM rollup WHERE $__timeFilter(ts)

-- Running total: no baseline. First bucket never before the zero point
SELECT greatest(date_bin(:step, ts, timestamptz '1970-01-01'),
                $__timeFrom()::timestamptz + interval '1 millisecond') AS bucket, ...
-- Zero point. Cast the macro: it is a quoted literal with no type
SELECT DISTINCT $__timeFrom()::timestamptz AS "time", series, 0::double precision FROM buckets
```

### Suggested Approach

1. Find the time predicate of each number: headline values, table, curves, selector lists, and
   each second user interface that copies the SQL.
2. Decide access before you add a range. Totals for a selected period show each entity's
   activity history, as the difference of two end dates also does. If a viewer must not see that
   history, give that viewer no selectable bound, and test that range parameters have no effect.
3. Add the lower bound. For a running total, delete the baseline and start at zero.
4. Check the first time bucket. An aligned bucket can start before the range. With a zero point
   at the range start, the line then goes down.
5. Make selector lists use the panel table and range. "All" means all listed values, so a
   value that is not listed is silently not counted.
6. Test behavior with rows before, inside, at the end of, and after the range. Expand each macro
   as the dashboard does, to a quoted literal without a type.
7. Recompute expected fixture counts. An entity with only earlier activity is no longer in the
   result. Also update measurement scripts that assert the total of all loaded rows.

If no container runtime is available for the database tests, start a temporary server from a
package manager in a node-local directory. Do not report the SQL as verified from reading only.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Typed test substitution | The test replaced the time macro with `timestamptz '...'` | The test passed for SQL that fails with the real quoted literal | Substitute a bare quoted literal |
| Bare macro with `DISTINCT` | `SELECT DISTINCT $__timeFrom()` as one arm of a `UNION` | `UNION types timestamp with time zone and text cannot be matched` | Cast to `timestamptz` |
| Bare macro plus interval | `$__timeFrom() + interval '1 millisecond'` | `invalid input syntax for type interval` | Cast before arithmetic |
| Fixed look-back list kept | Only the panels got the range bound; the list still held the last seven days | A past range could omit groups. A review found it | Check selector queries also |
| Fixture counts from reading | The expected number of entities included one with only earlier activity | Two database tests would fail. A review found it | Run the database tests before the review |

## Results & Parameters

### Configuration

```yaml
selector_variable:
  refresh: 2        # Grafana: refresh on time range change
range_bounds: inclusive
running_total_start: 0
```

### Expected Output

- A different range gives different totals.
- Each curve starts at zero and does not go down.
- Activity before or after the range is in no total.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Anonymized usage dashboard and web console | SQL on PostgreSQL 17, merged with CI passed | [notes](./dashboard-selected-time-range-bounds-every-number.notes.md) |
