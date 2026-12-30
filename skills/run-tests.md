---
name: run-tests
license: BSD-3-Clause
description: Execute test suites and report results. Use when validating code functionality, when a request names the exact verification command, revision, scope, and known failures, or when a long exact command must finish through a completion notification.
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
- A long exact test command must continue to completion without output polling
- A report must state the selected count and source locations for failures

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

# For one long exact command, start it once as a background task.
# End the turn without polling. Use its completion notification and final summary.
```

## Verified Workflow

1. **Set up test environment**: Ensure all dependencies installed
2. **Bind the source**: When the request names an exact revision or clean worktree, verify it before the run and verify it again after the run. If the binding fails, stop before testing and report the mismatch.
3. **Select tests**: Use the tests named in the request. When the request names one exact command, keep its targets, environment setup, and flags unchanged.
4. **Execute tests**: Run each selected command once without adding credentials, service endpoints, or extra test paths. Do not retry a failure that the request places outside the run. If one exact command may take minutes, start it once in the background. End the turn without polling and continue on the completion notification.
5. **Review results**: Report the selected count and passed, failed, skipped, and error counts from the final summary. For each skip, report the stated reason. Report warnings and deselected tests separately. Keep a separately named known blocker in its own result section.
6. **Handle failures**: Investigate only when the request allows a fix. Otherwise, report the failure or skip and do not expand the run.
7. **State the scope**: A passing selection proves only that selection. When a named known blocker fails, report the requested scope as incomplete. Do not claim a full-suite or full-CI result that did not run.

### Named Command Boundary

When a validation request supplies exact commands and states limits such as "do not edit", "do not supply a database DSN", or "do not run the broad profile", treat those limits as part of the request. The named commands are the complete evidence for that request.

- Verify an exact revision and clean-worktree requirement before and after the run.
- Do not add a credential or service endpoint to change a skip into a run.
- Do not widen the selection to a broader profile or a separately tracked baseline check.
- Do not retry or diagnose a failure that the request already classified as outside the run.
- Report a skip as a skip and name the reason that the test runner gives.
- Derive the selected count from the final summary as the sum of executed test outcomes (`passed`, `failed`, `error`, `skipped`, `xfailed`, and `xpassed`). When the summary reports only `N passed`, the selected count is `N`. Report deselected tests separately. Do not count warnings as selected tests or failures.
- Report each failure with its test node identifier, source file and line from the traceback, and assertion or error cause.
- Report only real failures from the named commands. A warning or a skip is not a failure.
- Keep a named known blocker separate. Report its RED result without merging it into a passing result.
- When a named known blocker fails, state that the requested scope is incomplete.
- If the command stops before collection or has no summary, report the exact command, exit status, relevant error text, and unavailable counts. Do not invent counts.

## Output Format

Test results:

- Exact revision and clean-worktree result when the request binds them
- Selected count as the sum of executed test outcomes
- Passed/failed/skipped/error counts and the reason for each skip
- Failure details (test node identifier, source file and line, assertion or error cause)
- Warnings and deselected tests reported separately
- Unavailable counts and the relevant error when no final summary exists
- A separate result for a named known blocker
- Execution time per test
- Test coverage metrics (if applicable)
- Scope verdict: complete for the requested scope, or incomplete with the reason

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| N/A | The source run executed one exact command in the background and read the completion result. | No failure occurred. One third-party deprecation warning did not affect test status. | Derive counts from the final summary and report warnings separately from failures. |
## Results & Parameters

- **Scope**: the exact commands, revision, and limits in the request.
- **Source binding**: exact revision and clean-worktree result before and after the run, when required.
- **Long exact command**: start it once in the background; end the turn without polling; use the completion notification and final summary.
- **Selected count**: sum the executed test outcomes from the final summary; report deselected tests separately.
- **Missing optional service**: report skipped; do not add a credential or endpoint.
- **Known blocker**: run only when named; report its result separately and leave the scope incomplete when it fails.
- **Excluded failures**: do not run or retry them; state that they were not retried.
- **Report**: selected, passed, failed, skipped, and error counts; skip reason; failure node identifiers and source locations; warnings separately; scope verdict.
- **Missing summary**: report the command, exit status, relevant error text, and unavailable counts.
- **Broader claims**: do not claim a full-suite, full-CI, or production-ready result that did not run.

## References

- See `generate-tests` skill for creating tests
- See `calculate-coverage` skill for coverage analysis
- See CLAUDE.md > TDD in Key Development Principles
