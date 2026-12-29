---
name: config-fallback-source-validation-parity
license: BSD-3-Clause
description: "Apply the same validation to a configuration value from every source, including fallback sources. Use when a reader validates its primary source (a file or runtime record) but returns a fallback source (an ambient environment variable or a default) without the same checks, or when primary-source tests pass but an invalid fallback value reaches the caller."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-ci
tags:
  - configuration
  - validation-parity
  - fallback-source
  - ambient-environment
  - fail-closed
  - test-matrix
---

# Validate Every Configuration Source With the Same Rules

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-29 |
| **Objective** | Prevent a configuration fallback branch from returning values that bypass the validation applied to the primary source. |
| **Outcome** | A configuration reader validated file-sourced connection values but returned ambient-environment fallback values without the same checks. A command-level test exposed the gap. The reader now validates the fallback values with the same rules. |
| **Verification** | verified-ci: the fix and its regression tests merged with required checks green. |

## When to Use

- A configuration lookup reads a primary source (a file or runtime record) and falls back to a second source (an ambient environment variable or a default) when the primary is absent.
- The primary-source path validates the value or raises a domain error on an invalid value, but the fallback branch returns its value directly.
- Primary-source tests pass, but an invalid value from the fallback path reaches the caller or appears only in a command-level or component test.
- A review asks for an end-to-end test of a command path that can use a fallback source.

## Verified Workflow

### Quick Reference

```text
Resolve the value from one source.
Validate the resolved value once, before return.
A fallback source is not an exemption from validation.
Test each source with the same invalid input; assert the same error.
```

### Suggested Approach

1. **Find the source selection point.** Locate where the reader chooses the primary source, the fallback source, or absence. Note which branch applies the validator.
2. **Validate after selection.** Apply one validator to the selected value, or call the same validator in every source branch, before the reader returns the value. Do not validate only the primary branch.
3. **Keep the established error contract.** Raise the same error type and message contract that the primary source already raises for an invalid value. Do not add a fallback-only error path.
4. **Test every source with the same invalid input.** Parameterize the invalid value over the primary source and the fallback source, and assert that both raise the same error. Include the valid value and the both-absent cases.
5. **Exercise the real reader.** Add or run a command-level or component test that sets the fallback source and drives the real source-selection code. A unit test with a fake context can bypass the reader and stay green while the fallback validation is missing.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| 1 | Validate only the file-sourced values | The file path raised a domain error on an invalid TLS value, while the ambient-environment fallback returned the same invalid value without a check | Validate the value after source resolution, or mirror the validator in the fallback branch |
| 2 | Rely on unit tests that inject a fake context | The fake supplied already-resolved values and never ran the reader's source selection, so the missing fallback check stayed green until a command-level test drove the real reader | Add a test that sets each source to the same invalid input and asserts the same error |

## Results & Parameters

| Source state | Expected behavior |
| --- | --- |
| Primary source set and valid | Use the primary value |
| Primary source set and invalid | Raise the established error |
| Primary source absent, fallback set and valid | Use the fallback value |
| Primary source absent, fallback set and invalid | Raise the same error as the invalid primary case |
| All sources absent | Return absent or raise the established missing-value error |

Validation matrix: one invalid value and one valid value against every source. Each invalid case must raise the same error; each valid case must return the same result.

## Verified On

| Context | Evidence | Details |
| --- | --- | --- |
| Configuration reader with file and ambient-environment sources in a Python CLI | verified-ci: the fix and its regression tests merged with required checks green | See [notes](config-fallback-source-validation-parity.notes.md) |

## References

- [shared-default-fallback-single-source](shared-default-fallback-single-source.md) — fallback default values and precedence.
- [config-explicit-path-fail-closed](config-explicit-path-fail-closed.md) — layered configuration loading and explicit-path errors.
- [tdd-workflow-and-test-coverage-expansion](tdd-workflow-and-test-coverage-expansion.md) — test seams and coverage for reader paths.
