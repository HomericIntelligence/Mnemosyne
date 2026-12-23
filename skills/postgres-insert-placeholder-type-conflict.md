---
name: postgres-insert-placeholder-type-conflict
description: "Resolve PostgreSQL placeholder type inference conflicts when one bind parameter supplies a column value and an expression such as a timestamp plus interval. Use when prepared statements fail with 'inconsistent types deduced for parameter $N'."
category: debugging
date: 2026-12-23
version: "1.0.0"
user-invocable: false
tags: [postgresql, sql, parameter-inference, interval, timestamp, prepared-statement, tests]
---

# PostgreSQL INSERT Placeholder Type Conflict

## Overview

| Field | Value |
| -------- | ------- |
| **Date** | 2026-12-23 |
| **Objective** | Eliminate PostgreSQL parameter type inference conflicts in parameterized INSERT statements and test fixtures. |
| **Outcome** | successful |

## When to Use

- A prepared PostgreSQL statement fails with `inconsistent types deduced for parameter $N`, and the detail names two types such as `interval` and `timestamp with time zone`.
- The same placeholder appears more than once in `INSERT ... VALUES` or another parameterized statement, and one occurrence is a column value while another is an arithmetic expression.
- A test fixture derives a timestamp or interval from a bound value with an expression such as `$1 + interval '4 minutes'`.

## Verified Workflow

### Quick Reference

Bind derived values as separate parameters in application code:

```sql
INSERT INTO sample (ts_bucket, metric, last_ts)
VALUES ($1, $2, $3)
```

Pass `(bucket, metric, bucket + timedelta(minutes=4))` from the caller. If the database must compute the value, cast every occurrence to one explicit type:

```sql
VALUES ($1::timestamptz, $2::text, $1::timestamptz + interval '4 minutes')
```

### Suggested Approach

1. Read the server detail. It names the parameter number and the two inferred types.
2. Find every occurrence of that placeholder in the statement.
3. Prefer application-side calculation. Pass the derived timestamp or number as a separate typed parameter. This removes ambiguous operator resolution and makes the fixture value explicit.
4. If SQL must compute the value, add the same explicit cast to each occurrence of the placeholder (`$1::timestamptz`). Do not rely only on the target column type when the same placeholder also enters an expression.
5. Run the query against a real PostgreSQL instance. A mock connection or a SQL string assertion does not test PostgreSQL parameter inference.
6. In a regression fixture, use all rows or metrics that the query aggregate requires. A fixture that produces the same result before and after the fix does not prove the fix.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| -------- | ---------------- | --------------- | ------------- |
| Reuse one timestamp placeholder in two SQL roles | `VALUES ($1, $2, ..., $1 + interval '4 minutes')` with one timestamp parameter | PostgreSQL inferred the placeholder as both `interval` and `timestamp with time zone` while preparing the statement | Pass the derived timestamp as a separate parameter or cast every use |
| Rely on the target column type | The first value assigned `$1` to a `timestamptz` column | The arithmetic expression added a competing type rule and the parameter inference conflicted | Make the type explicit at every use when one placeholder has multiple roles |
| Test the fix with a single-metric fixture | Inserted one metric while the query aggregate took a minimum across six metrics | The old query and the fixed query returned the same aggregate, so the regression test did not fail on the old code | Populate every metric or row that the changed aggregate includes |

## Results & Parameters

### Configuration

```python
# Application-side derivation avoids SQL type inference on a reused placeholder.
await conn.execute(
    """
    INSERT INTO sample (ts_bucket, metric, last_ts)
    VALUES ($1, $2, $3)
    """,
    bucket,
    metric,
    bucket + timedelta(minutes=4),
)
```

```sql
-- SQL-side derivation with one type at each occurrence.
INSERT INTO sample (ts_bucket, metric, last_ts)
VALUES ($1::timestamptz, $2::text, $1::timestamptz + interval '4 minutes')
```

### Expected Output

- The statement prepares and executes without `inconsistent types deduced for parameter`.
- The test compares the intended row values on a real PostgreSQL instance.
- The regression test fails on the old query and passes on the fixed query.

## Verified On

| Project | Context | Details |
| -------- | --------- | --------- |
| PostgreSQL integration test suite | Parameterized latency rollup fixture | CI raised the type inference error; passing the derived timestamp as a separate parameter made the PostgreSQL test pass. |

## References

- [PostgreSQL type conversion](https://www.postgresql.org/docs/current/typeconv.html)
- [PostgreSQL value expressions](https://www.postgresql.org/docs/current/sql-expressions.html)
