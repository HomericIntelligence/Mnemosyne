---
name: sql-select-expression-preserves-column-alias
description: "Keep a SQL SELECT item's output column name when you replace its bare column with an expression. Use when: (1) a query changes a column such as `metric` to an expression, for example to prefix a label with a mode value, (2) a time-series panel legend or a test reads the result column by name, or (3) the database-backed test tier is skipped in the local session."
category: debugging
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - sql
  - postgresql
  - select-alias
  - column-name
  - time-series
  - output-column
  - regression-guard
---

# SQL SELECT Expression Preserves Column Alias

**Supporting details:** [notes](./sql-select-expression-preserves-column-alias.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Keep the result-column name contract when a bare selected column becomes an expression. |
| **Outcome** | Successful: the expression carries the original alias, and a static check holds the name without the database tier. |

## When to Use

- You replace a bare column in a SQL `SELECT` list with an expression, for example to prefix a label with a mode value.
- A time-series panel takes its series name from a result column, or a test reads a row column by name such as `row["metric"]`.
- The database-backed test tier cannot run in the local session, or its checked-in assertion reads a column by name.

## Verified Workflow

### Quick Reference

```sql
-- Keep the output name on the computed expression:
SELECT ts AS "time", mode || ' · ' || metric AS metric, sum(value) AS value
FROM rollup
GROUP BY 1, 2
```

### Suggested Approach

1. Preserve the original output name when a bare column becomes an expression. Write `mode || ' · ' || metric AS metric`, not `mode || ' · ' || metric`. PostgreSQL assigns the name `?column?` to an unaliased expression, so the old name no longer exists as a result column.
2. Check each consumer of the column name before you change the query: the panel label contract, the legend, and each test that indexes a record by that name. A read such as `row["metric"]` raises `KeyError` when the alias is missing.
3. Keep the prefix column in the grouping when the query groups by position. `GROUP BY 1, 2` with the same expression in both places is valid. If the prefix column is part of the row key, the group is exact.
4. Add a static guard to the query-shape test. Assert that the query text contains the expression with `AS <name>` and that the removed filter is absent. The guard runs without the database tier, so the defect cannot reach the label-gated job alone.
5. If the database tier cannot run locally, report that it skipped. Do not treat arithmetic or a passing static test as evidence that the query result columns are correct.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ------------- |
| Verify only with the local test run | Ran the module without the database DSN; the database-backed test skipped and the query-shape test passed | The unaliased expression passed every local test and would fail when the database tier read the column by name | A skipped database tier does not verify SQL column names; add a static check for the name contract |
| Read the label value only | Assumed the displayed prefix value proved the change was correct | The value is correct, but the series name and named-column readers use the result column name | Preserve the alias when the bare column becomes an expression |

## Results & Parameters

### Configuration

```yaml
select_alias: required              # keep the original output name when a bare column becomes an expression
postgres_unnamed_column: '?column?'
static_guard:
  contains: "<expression> AS <name>"
  excludes: "<removed filter>"
```

### Expected Output

- The result columns are the time column, the original contract name, and the value column.
- The static guard fails when the alias is missing.
- The database-backed assertions can read the label column by name.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A provisioned dashboard query set | Five PostgreSQL queries gained a mode-prefixed label; the database tier skipped in the local session | One query lost its `AS metric` alias; the reviewer found it, and a static guard over all five queries holds the contract |

## References

- [PostgreSQL SELECT list output column names](https://www.postgresql.org/docs/current/sql-select.html)
- [Dashboard rollup freshness anchor timeout](dashboard-rollup-freshness-anchor-timeout.md)
