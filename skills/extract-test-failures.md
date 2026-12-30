---
name: extract-test-failures
license: BSD-3-Clause
description: "Extract and summarize test failures from an exact test run or log. Use when a delegated read-only run needs a failure report, when one failure is pre-identified or intentional, when many failures share a root cause, when each failing test needs a source location, or when a captured warning names an exception without a traceback."
category: testing
date: 2025-12-30
version: "1.2.0"
user-invocable: false
tags: [testing, pytest, failure-report, known-failure, expected-failure, source-location, exact-command, read-only, warning-location, swallowed-exception, traceback]
---
# Extract and Summarize Test Failures

Parse a test log or exact test run to extract failure information and create a concise report.

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2025-12-30 |
| **Objective** | Report the result of a test run without losing failure identities, known failures, or source locations. |
| **Outcome** | Operational. Reports preserve the exact run scope, isolate pre-identified failures, group shared failures, and keep log, catch, and raise locations distinct. |

## When to Use

- A caller gives an exact test command, environment prefix, or test-file list and asks for the result.
- A caller identifies an intentional fixture update, known failure, or expected failing test and asks to report it separately.
- CI or a local run fails and you need to extract and classify the failures.
- Several tests fail at the same exception, guard, or helper stack.
- Each failing test needs a node identifier and source location for review or follow-up.
- A failure includes a captured warning or log record that names an exception without a traceback.

## Verified Workflow

### Quick Reference

```bash
# Run only the requested command. Do not change files or add tests.
<preserved-command> > <run-log> 2>&1

# Extract failed node identities and summary lines.
grep -E '^(FAILED|ERROR)' <run-log>

# Get details with context.
grep -B 5 -A 10 -E '^(FAILED|ERROR)|Error|exception' <run-log>
```

### Suggested Approach

1. **Preserve the requested command and scope.** Run exactly the command, environment prefix, and test-file list that the caller gives. Do not edit files, rerun failures, or run other tests unless the caller authorizes that action. Record the exit status, total counts, warnings, and duration.
2. **Extract every failure identity.** Keep every `FAILED` and `ERROR` test identifier. Classify each failure by error shape: assertion, runtime error, timeout, or guarded effect. Do not replace the full list with a count or one representative test.
3. **Separate pre-identified failures first.** When the caller marks a failure as intentional, known, or expected to remain, put it in its own section. State whether it remains, changed, or disappeared. Do not merge it into the other failure groups, even when it shares an exception type with them.
4. **Group the other failures by shared failure boundary.** When several tests fail at the same guard, helper, or exception, give one representative causal path and one set of common source locations. Keep different root causes in separate groups.
5. **Keep a source location for each test.** For each failing test, record its test node identifier, test source location, and error type. For an indirect failure, show the path from the test helper to the common failing frame. Distinguish the assertion site from the guard or runtime frame that raised the error.
6. **Separate a warning log location from the exception origin.** When a failure includes a captured warning, keep these anchors distinct:
   - the failed assertion or test line from the failure traceback;
   - the warning message with its exception class and text;
   - the log record location, which identifies the logging call that emitted the message;
   - the catch boundary, which is visible only from source inspection or a traceback;
   - the original raise location, which is visible only from a traceback or exception chaining.

   A shared warning helper emits the warning, so its file and line are not the raise site. If the warning omits a traceback and exception chaining, state that the original raise location is unavailable. Read source only within the permitted scope to identify the catch boundary; do not invent a raise location.
7. **Report only observed results.** State the counts, exit status, duration, and any material warning. State when no files changed and no other tests ran. Do not claim a fix, a baseline comparison, or a pass that the run did not prove.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Cite the warning log location as the exception origin | Report the file and line from the captured warning as the raise site. | The log record points to the logging call, often inside a shared warning helper. The catch boundary and raise site are separate locations. | Report the log record location as the emission site. Give a raise location only when a traceback or exception chaining shows it. |
| Widen the test run to recover a missing traceback | Add another test command after the requested command produced a warning without a traceback. | The extra command violates an exact-command limit and is not part of the requested evidence. | Keep the requested command scope. Use permitted source inspection to find the catch boundary, and state that the original raise location is unavailable. |

## Results & Parameters

### Configuration

```yaml
failure_report:
  command: <exact-requested-command>
  scope: <requested-test-files-only>
  expected_failures:
    - test_id: <test-node-id>
      instruction: <intentional-fixture-or-known-failure>
      reporting: separate section
  other_failures:
    group_by: shared failure boundary and exception
    per_test: [test-node-id, test-source-location, error-type]
    per_group: [representative-causal-path, common-source-locations]
  caught_warning:
    keep_separate: [assertion-location, warning-message, logging-call-location, catch-boundary-location, raise-location]
    raise_location: from traceback or exception chaining only
    missing_traceback: state unavailable
  summary: [exit-status, passed-count, failed-count, warning-count, duration]
```

### Expected Output

- An outcome line with pass and fail counts, exit status, and duration.
- One separate section for each pre-identified failure. State when it remains.
- One group for each other root cause. Name every affected test and its source location.
- For a captured warning, a log call location distinct from the catch boundary and original raise location. State when the traceback or chaining is absent.
- A scope statement that names the tests that ran and state when no files changed or no other tests ran.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A private Python repository | One read-only test run with an intentional fixture failure and a shared guard failure across several tests | See [notes](extract-test-failures.notes.md). |
| A private Python repository | One read-only focused test run with two assertion failures that emitted captured warnings without tracebacks | See [notes](extract-test-failures.notes.md). |

## References

- [Run tests](run-tests.md) — execution workflow and environment setup.
- [Local failure set baseline diff](local-failure-set-baseline-diff.md) — compare head and base failure sets when ownership is the question.
- [PR CI failure triage](pr-ci-failure-triage-preexisting-vs-introduced.md) — CI-specific classification of pre-existing and introduced failures.
- [Test diff analyzer](test-diff-analyzer.md) — identify flaky tests across runs.
- [Silent boundary observability](silent-boundary-observability-exception-classification.md) — add traceback capture at broad exception boundaries.
- [Typed boundary cause diagnostic on exit](typed-boundary-cause-diagnostic-on-exit.md) — add an exception cause to fixed failure output.
- [Preserve primary failure diagnostics](preserve-primary-failure-diagnostics.md) — keep original failure evidence when follow-up probes fail.
