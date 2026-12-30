---
name: run-tests
license: BSD-3-Clause
description: Execute test suites and report results. Use when validating code functionality, when a request names the exact verification command, revision, scope, and known failures, or when a test run stops during collection before any test executes.
category: testing
date: '2026-03-19'
version: 1.3.0
mcp_fallback: none
tier: 1
---
# Run Tests

## Overview

| Item | Details |
| ------ | --------- |
| Date | N/A |
| Objective | Execute test suites to verify code functionality and identify regressions or failures. - Pre-commit validation |
| Outcome | Operational |

Execute test suites to verify code functionality and identify regressions or failures.

## When to Use

- Pre-commit validation
- Running tests after changes
- Verifying test suite passes
- Generating test reports
- A request names an exact verification command, revision, and limits on the work
- A request names failures that must stay separate and must not be retried
- A test run stops during collection, for example with a source `SyntaxError`, before any test executes

### Quick Reference

```bash
# Run all tests with Mojo
pixi run mojo test -I . tests/

# Run specific test file
mojo test -I . tests/shared/core/test_example.mojo

# Run with verbose output
mojo test -I . tests/ -v

# Python pytest
pytest tests/
pytest tests/ -v --tb=short
```

## Verified Workflow

1. **Set up test environment**: Ensure all dependencies installed
2. **Bind the source**: When the request names an exact revision or clean worktree, verify it before the run and verify it again after the run. If the binding fails, stop before testing and report the mismatch.
3. **Select tests**: Use the tests named in the request. When the request names one exact command, keep its targets, environment setup, and flags unchanged.
4. **Execute tests**: Run each selected command once without adding credentials, service endpoints, or extra test paths. Do not retry a failure that the request places outside the run.
5. **Review results**: Report passed, failed, and skipped counts. For each skip, report the stated reason. Keep a separately named known blocker in its own result section. If collection stops before execution, report the collection error and zero executed tests; do not report a test result.
6. **Handle failures**: Investigate only when the request allows a fix. Otherwise, report the failure or skip and do not expand the run. Include the source path and line number when the runner reports a collection error at a source location.
7. **State the scope**: A passing selection proves only that selection. When a named known blocker fails, report the requested scope as incomplete. Do not claim a full-suite or full-CI result that did not run.

### Named Command Boundary

When a validation request supplies exact commands and states limits such as "do not edit", "do not supply a database DSN", or "do not run the broad profile", treat those limits as part of the request. The named commands are the complete evidence for that request.

- Verify an exact revision and clean-worktree requirement before and after the run.
- Do not add a credential or service endpoint to change a skip into a run.
- Do not widen the selection to a broader profile or a separately tracked baseline check.
- Do not retry or diagnose a failure that the request already classified as outside the run.
- Report a skip as a skip and name the reason that the test runner gives.
- Report only real failures from the named commands. A warning or a skip is not a failure.
- Keep a named known blocker separate. Report its RED result without merging it into a passing result.
- When a named known blocker fails, state that the requested scope is incomplete.

### Collection Error Is Not a Test Result

A collection error stops the run before any test executes. An example is a source `SyntaxError` from a repeated keyword argument. Do not classify this event as a failed, passed, or skipped test.

- Report the runner exit code and the collection error class, for example `ERROR collecting <test-path>` and `SyntaxError: keyword argument repeated: <name>`.
- Include the source path and line number that the runner reports.
- State that zero tests executed. Do not claim that other requested test targets ran or passed.
- If the request limits the run to exact commands and forbids edits, do not fix the source or run other tests. Return the collection failure to the caller with the source location.
- When a fix is allowed, remove the duplicate keyword or other syntax defect at the reported location, then rerun the exact requested command.

## Output Format

Test results:

- Exact revision and clean-worktree result when the request binds them
- Total tests run
- Passed/failed/skipped counts and the reason for each skip
- Collection error details, source location, and a statement that zero tests ran when collection stops the run
- Failure details (assertion message, stack trace)
- A separate result for a named known blocker
- Execution time per test
- Test coverage metrics (if applicable)
- Scope verdict: complete for the requested scope, or incomplete with the reason

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Exact test command with a source syntax error | Ran the named test selection in a read-only verification request. | Collection aborted at one test module because a keyword argument was repeated; no test executed. | Report a collection error, its source path and line number, the runner exit code, and zero executed tests. It is not a test failure or a skip. |
## Results & Parameters

- **Scope**: the exact commands, revision, and limits in the request.
- **Source binding**: exact revision and clean-worktree result before and after the run, when required.
- **Missing optional service**: report skipped; do not add a credential or endpoint.
- **Known blocker**: run only when named; report its result separately and leave the scope incomplete when it fails.
- **Excluded failures**: do not run or retry them; state that they were not retried.
- **Collection error**: report the runner exit code, error class, source path and line, and zero executed tests. Do not report it as a test failure.
- **Exact-command limit**: return the collection error without an edit or a substitute test target when the request forbids them.
- **Report**: passed, failed, and skipped counts; skip reason; real failures only; collection error details when present; scope verdict.
- **Broader claims**: do not claim a full-suite, full-CI, or production-ready result that did not run.

## References

- See `generate-tests` skill for creating tests
- See `calculate-coverage` skill for coverage analysis
- See CLAUDE.md > TDD in Key Development Principles
