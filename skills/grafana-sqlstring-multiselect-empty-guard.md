---
name: grafana-sqlstring-multiselect-empty-guard
description: "Keep every Grafana `:sqlstring` placeholder inside `ANY(ARRAY[...]::text[])` so an empty multiselect expands to valid SQL, and derive selected-value lists by filtering a known-value union. Use when: (1) a dashboard guard rejects unwrapped placeholders or empty `IN ()` predicates, (2) a panel query expands multiselect values with `:sqlstring`, (3) you need the selected values as rows without `unnest(ARRAY[...])`, or (4) panel SQL tests must expand time macros."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - grafana
  - sql
  - postgresql
  - multiselect
  - sqlstring
  - placeholder
  - empty-selection
  - dashboard
  - panel-sql-test
---

# Grafana Multiselect SQL: Safe Empty Expansion

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Keep Grafana multiselect panel SQL valid for empty, single, and many selections, and make the selected values usable as rows. |
| **Outcome** | Operational. A guard accepts every placeholder only inside `ANY(ARRAY[...]::text[])`, and the selected-value list is derived from a known-value union. |

## When to Use

- A dashboard check rejects a `${variable:sqlstring}` placeholder that is not inside `ANY(ARRAY[...]::text[])`, or rejects a rendered empty `IN ()`.
- A panel needs a list of the selected cluster, model, user, or other multiselect values as rows.
- A query uses `unnest(ARRAY[${variable:sqlstring}]::text[])` or stores the array in a CTE.
- A panel SQL test must expand `$__timeFilter`, `$__timeFrom()`, and `$__timeTo()` and must fail on an unexpanded `$__` macro.

## Verified Workflow

### Quick Reference

```sql
-- Keep the placeholder inside the guarded wrapper.
WHERE t.cluster = ANY(ARRAY[${cluster:sqlstring}]::text[])

-- Derive the selected values from a known-value union instead of unnest.
WITH selected AS (
  SELECT DISTINCT cluster
  FROM (
    SELECT cluster FROM first_table
    UNION
    SELECT cluster FROM second_table
  ) AS known
  WHERE cluster = ANY(ARRAY[${cluster:sqlstring}]::text[])
)
```

### Suggested Approach

1. Write every SQL-string multiselect placeholder as `ANY(ARRAY[${name:sqlstring}]::text[])`. Grafana expands an empty selection to `ANY(ARRAY[]::text[])`, which is valid SQL. An unwrapped `ARRAY[${name:sqlstring}]` or an `IN (${name:sqlstring})` can expand to invalid or ambiguous SQL.
2. Do not store the multiselect array in a CTE and unnest it. The placeholder leaves the guarded wrapper, and the dashboard guard rejects it. Keep each use in the `ANY(...)` predicate.
3. When you need selected values as rows, filter a union of the known value columns with the guarded predicate. In the dashboard query family, also confirm that this union is complete for every value the variable can select. If the variable lists values from the same union, the universe is complete; if a selected value can have no row in any source table, the union cannot produce it.
4. Apply the same wrapper to every variable in model, user, and time-filtered paths. Use explicit `IS NULL` checks for `NULL`-able columns instead of adding a second variable expression.
5. For a panel SQL test helper, expand `$__timeFilter(column)` to a half-open range, replace `$__timeFrom()` and `$__timeTo()` with quoted ISO literals, and raise on any remaining `$__` macro. Substitute the quoted literal without an extra cast; callers that already write `::timestamptz` then keep one cast instead of a double cast.
6. Run the static multiselect guard and the panel SQL on a real database when its tier is available. If the database tier is unavailable, report that limit and keep the static guard.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ------------- |
| Unnest the variable array directly | `SELECT unnest(ARRAY[${cluster:sqlstring}]::text[]) AS cluster` | The placeholder is outside `ANY(ARRAY[...])`, so the dashboard guard rejects the query and an empty selection does not use the guarded form | Keep every `:sqlstring` use inside `ANY(ARRAY[...]::text[])` |
| Store the selected array in a bounds CTE | Put the array in a CTE near the time bounds | The guard still sees an unwrapped placeholder, and every consumer outside the guard fails the check | Inline the guarded predicate at each use |
| Add a cast in the test helper macro replacement | Replaced `$__timeFrom()` with `'timestamp'::timestamptz` | Queries that already end in `::timestamptz` get a double cast | Replace the macro with the quoted literal only |

## Results & Parameters

### Configuration

```yaml
safe_placeholder: "ANY(ARRAY[${variable:sqlstring}]::text[])"
empty_expansion: "ANY(ARRAY[]::text[])"
panel_sql_macros:
  - "$__timeFilter(column)"
  - "$__timeFrom()"
  - "$__timeTo()"
unexpanded_macro_check: "reject any remaining $__ token"
```

### Expected Output

- An empty multiselect produces valid SQL and no matching rows.
- A single or many selection filters the panel correctly.
- The panel SQL test raises on an unexpanded macro.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A provisioned dashboard query set | dashboard panel SQL and a static multiselect guard | Static guard and rendered SQL checks passed; the database tier was not available in the local session |

## References

- [Grafana variable syntax](https://grafana.com/docs/grafana/latest/dashboards/variables/variable-syntax/)
- [PostgreSQL `ANY` expression](https://www.postgresql.org/docs/current/functions-comparisons.html#FUNCTIONS-COMPARISONS-ANY)
