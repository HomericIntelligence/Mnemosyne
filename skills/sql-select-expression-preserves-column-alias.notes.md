# Supporting details: SQL SELECT expression preserves column alias

## Session evidence

One review exchange over a dashboard query change. Five PostgreSQL
queries gained a mode prefix on their label expression, and the mode
filter was removed.

- The changed query text passed the local module run: the query-shape
  assertion passed and the database-backed test skipped because the
  database DSN was not set.
- The first review found that one query selected
  `mode || ' · ' || metric` without `AS metric`. PostgreSQL names that
  result column `?column?`.
- The same review traced two consumers of the name: the time-series
  panel label contract and the new database-backed assertion that reads
  `row["metric"]`. That assertion would raise `KeyError` when the
  database tier ran.
- The repair added `AS metric` and a static check over all five queries:
  each must contain the mode-prefixed expression with `AS metric`, and
  must not contain the removed filter.
- The local module run after the repair passed, and the database-backed
  test still skipped in that session.
- The database-backed tier did not execute locally in that session. The
  observed evidence is the static check and the query text.

## General rule

When a bare selected column becomes an expression, keep its output name
with `AS <name>`. An unaliased expression in PostgreSQL has the name
`?column?`. Named-column readers then fail before any assertion runs.
