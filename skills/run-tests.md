---
name: run-tests
license: BSD-3-Clause
description: Execute test suites and report results. Use when validating code functionality or when a request names the exact verification command and scope.
category: testing
date: '2026-03-19'
version: 1.1.0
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
- A request names an exact verification command and limits the work to validation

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
2. **Select tests**: Use the tests named in the request. When the request names one exact command, keep its targets, environment setup, and flags unchanged.
3. **Execute tests**: Run the selected test command without adding credentials, service endpoints, or extra test paths.
4. **Review results**: Report passed, failed, and skipped counts. For each skip, report the stated reason.
5. **Handle failures**: Investigate only when the request allows a fix. Otherwise, report the failure or skip and do not expand the run.

### Named Command Boundary

When a validation request supplies one command and states limits such as "do not edit", "do not supply a database DSN", or "do not run the broad profile", treat those limits as part of the request. The named command is the complete evidence for that request.

- Do not add a credential or service endpoint to change a skip into a run.
- Do not widen the selection to a broader profile or a separately tracked baseline check.
- Report a skip as a skip and name the reason that the test runner gives.
- Report only real failures from the named command. A warning or a skip is not a failure.

## Output Format

Test results:

- Total tests run
- Passed/failed/skipped counts and the reason for each skip
- Failure details (assertion message, stack trace)
- Execution time per test
- Test coverage metrics (if applicable)

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| N/A | Direct approach worked | N/A | Solution was straightforward |
## Results & Parameters

- **Scope**: the exact command and limits in the request.
- **Missing optional service**: report skipped; do not add a credential or endpoint.
- **Report**: passed, failed, and skipped counts; skip reason; real failures only.

## References

- See `generate-tests` skill for creating tests
- See `calculate-coverage` skill for coverage analysis
- See CLAUDE.md > TDD in Key Development Principles
