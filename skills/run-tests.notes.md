# Notes

Migrated from plugins/uncategorized/skills/run-tests/ on 2026-01-02.

## 2026-12-29 — Named read-only validation command

A read-only validation request named an exact pytest selection and forbade edits, a database DSN, a broad profile, and separately tracked baseline failures. The exact command selected seven tests: 2 passed, 5 skipped, and 0 failed. Every skip named a missing pinned PostgreSQL TLS test service.

This case supports one rule: treat the named command and its limits as the complete validation scope. Report skip reasons without expanding the run, and report only real failures from that command.
