# Notes

Migrated from plugins/uncategorized/skills/run-tests/ on 2026-01-02.

## 2026-12-29 — Named read-only validation command

A read-only validation request named an exact pytest selection and forbade edits, a database DSN, a broad profile, and separately tracked baseline failures. The exact command selected seven tests: 2 passed, 5 skipped, and 0 failed. Every skip named a missing pinned PostgreSQL TLS test service.

This case supports one rule: treat the named command and its limits as the complete validation scope. Report skip reasons without expanding the run, and report only real failures from that command.

## 2026-12-29 — Exact-head receipt with a separate known blocker

A read-only verification request fixed an exact revision, required a clean worktree, named three checks, and named one known blocker separately. The selected checks and documentation check passed. The named blocker failed. The report preserved the first results, did not retry the excluded baseline failures, and stated that the requested scope was incomplete.

This case adds three decision rules: bind the exact source before and after the run, keep a known blocker in a separate RED result, and state incomplete scope when that blocker fails. A passing subset does not support a full-suite or full-CI claim.

## 2026-12-30 — Long exact command with an all-pass summary

A bounded validation run executed one exact `pytest -q` command from a worktree over eight test files. The command used explicit temporary and cache directories and started once as a background shell. No file was edited and no other test command ran. The completion notification returned `185 passed, 1 warning in 471.15s`; the warning came from a third-party plugin source.

The summary had no skipped, deselected, xfailed, xpassed, or error counts, so the selected count equaled the passed count of 185. No test failure occurred, and the report named the warning separately. An extra `--collect-only` command was not run because the request required one exact command and no other tests. This case supports the rules to wait on the completion notification without polling, derive selected count from the executed outcome sum, separate warnings from failures, and report failure source locations.
