# Notes

Migrated from plugins/uncategorized/skills/run-tests/ on 2026-01-02.

## 2026-12-29 — Named read-only validation command

A read-only validation request named an exact pytest selection and forbade edits, a database DSN, a broad profile, and separately tracked baseline failures. The exact command selected seven tests: 2 passed, 5 skipped, and 0 failed. Every skip named a missing pinned PostgreSQL TLS test service.

This case supports one rule: treat the named command and its limits as the complete validation scope. Report skip reasons without expanding the run, and report only real failures from that command.

## 2026-12-29 — Exact-head receipt with a separate known blocker

A read-only verification request fixed an exact revision, required a clean worktree, named three checks, and named one known blocker separately. The selected checks and documentation check passed. The named blocker failed. The report preserved the first results, did not retry the excluded baseline failures, and stated that the requested scope was incomplete.

This case adds three decision rules: bind the exact source before and after the run, keep a known blocker in a separate RED result, and state incomplete scope when that blocker fails. A passing subset does not support a full-suite or full-CI claim.

## 2026-12-30 — Collection error on an exact read-only command

A read-only test-runner request named an exact pytest command and forbade edits and other test runs. Pytest stopped during collection at one test module with `SyntaxError: keyword argument repeated: <keyword>` at a reported source line. It returned exit code 2, reported one collection error, and executed zero tests. The report named the failure and source location and stated that the other requested tests did not run.

This case adds one rule: a collection error before execution is not a test failure, a pass, or a skip. Report its error class, source path and line, runner exit code, and zero executed tests. A repeated keyword argument indicates a duplicate keyword in the source at that line. If the request forbids edits and extra tests, return that evidence without changing the source or widening the run.
