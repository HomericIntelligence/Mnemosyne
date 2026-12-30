---
name: bounded-test-report-environment-suspects
license: BSD-3-Clause
description: "Report every failed test from a bounded read-only test command, and mark host-environment suspects without rerunning or editing files. Use when: (1) a caller gives one exact test command and prohibits edits and other test runs, (2) a failure stops in a mode, ownership, port-lease, or stale-fixture precondition, (3) a long completion message omits the middle of its failure list, or (4) a parent needs raw counts and source locations before it decides on a baseline rerun."
category: testing
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [test-report, exact-command, read-only, environment-suspect, umask, port-lease, truncated-output, failure-location]
---

# Bounded Test Report with Environment Suspects

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-30 |
| **Objective** | Give complete raw failure evidence for a bounded exact test command, and identify host-environment suspects without exceeding the allowed test scope. |
| **Outcome** | Operational. The report keeps every failure and its source location, separates host-environment signatures from confirmed defects, and states that attribution needs a later authorized rerun. |

## When to Use

- A caller supplies one exact test command and limits the work to no edits and no other test runs.
- A failure message names a mode, ownership, ancestor-chain, port-lease, or stale-fixture precondition.
- Several failures stop at the same precondition before the changed behavior runs.
- A long test task continues in the background, and its completion output omits the middle failure blocks.
- A parent agent needs raw selected, pass, fail, xfail, skip, and warning counts before it decides on a baseline comparison.

## Verified Workflow

### Quick Reference

```text
1. Run the exact command once. Do not add environment pins, flags, tests, or edits.
2. Read the persisted full output when a completion view truncates the middle.
3. Report raw outcome counts and every FAILED or ERROR node at its test source line.
4. Read the failing frame and exception. Mark a precondition failure as an environment suspect.
5. Keep the suspect in the failure list. State that a controlled rerun is necessary to confirm it.
```

### Suggested Approach

1. **Freeze the request scope.** Do not prepend a missing umask pin, replace the temporary root, add flags, select only the failures, or run a collection-only command when the caller requires exact execution. Record the command, working directory, exit status, and duration.
2. **Recover the complete output.** When an automatically backgrounded command reports that the middle of its output was omitted and names a saved full-output path, read that path directly. Count the `FAILED` and `ERROR` blocks and compare the count with the terminal summary. Do not report the result from the visible part only.
3. **Count the terminal outcomes.** When the summary gives them, `selected` is the sum of executed outcome counts: `passed`, `failed`, `error`, `skipped`, `xfailed`, and `xpassed`. Do not count warnings or deselected tests as selected or failed. Report warnings separately. If startup or collection failed before a summary, report the command, exit status, relevant error text, and that counts are unavailable.
4. **List every failure with source locations.** For each failed or error node identifier, give the test assertion location from the failure traceback, the error type and message, and the nested raising source location when a guard or helper raised the error. List each parametrized case separately. Group entries only when they share a cause, and keep every node identifier and location.
5. **Read the failure boundary before classification.** Treat these signatures as environment suspects, not confirmed defects:
   - A mode or ownership guard names an octal mode on a test-created or inherited temporary path. A permissive ambient `umask` can create the observed directory mode. When the task permits non-test read-only probes, `umask` and `stat` can support the suspect label.
   - A port-lease or bind check rejects an ephemeral port that the test selected. Another host process or a port-selection race can hold the port.
   - A previous-release or fixture check reports a missing or mismatched input. Trace the input producer before you call it a production rollback break.
   A product assertion failure stays an observed failure. Without a baseline or a controlled rerun, do not call it a regression.
6. **State the limits.** Keep every environment suspect in the failed count. Do not report the run as green, do not call all failures environmental without controlled evidence, and do not edit a guard or fixture to get a green result. Name the variable that an authorized rerun could control, such as a neutral umask, a private owner-only temporary root, an isolated port, or a clean fixture, but do not run that check now.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | -------------- |
| Re-ran one failed node under a stricter umask to confirm attribution | The confirmation run used a test command outside the exact request | It violated the exact-command and no-other-tests limits | Report the raw failure with the observed mode and ambient umask evidence as an environment suspect, and leave confirmation to an authorized rerun |
| Reported failures visible in a truncated completion message | The completion view omitted the middle failure blocks and kept only its edges and summary | The report omitted failures and source locations that were in the persisted output | Read the saved full output and reconcile every failure block with the summary count |
| Prepared a test fix for a group-writable temporary fixture | A correct mode guard refused a directory created under a permissive ambient umask | No product behavior ran, and the guard described the environment correctly | Keep the guard, report the host-environment suspect, and make no edit |
| Called a stale fixture mismatch a rollback break | A compatibility check raised on a missing model or identity value | The failing input came from a fixture or previous-release tree that the run did not trace | Report the mismatch and trace its producer before a compatibility verdict |
| Removed environment suspects from the failed count | Treated the failures as setup noise or skips | The command exited nonzero and reported them as test failures | Keep them in the failed count until a controlled rerun proves otherwise |

## Results & Parameters

### Configuration

```yaml
bounded_test_report:
  command: "<exact requested command>"
  edits: false
  extra_tests: false
  full_output: "<persisted output path when the completion view has a middle cut>"
  counts:
    selected: "sum of executed outcome counts from the terminal summary"
    passed: "<number>"
    failed: "<number>"
    errors: "<number>"
    skipped: "<number>"
    xfailed: "<number>"
    xpassed: "<number>"
    warnings: "<number; separate from failures>"
  failures:
    - test: "<node identifier>"
      assertion_location: "<file:line>"
      raising_location: "<file:line or same>"
      error: "<type and message>"
      classification: "observed-failure | environment-suspect"
      evidence: "<observed mode, port, or fixture field>"
  limits:
    - "no baseline comparison"
    - "controlled rerun not authorized"
```

### Expected Output

- Raw selected, pass, fail, error, skip, xfail, xpass, and warning counts with the exit status and duration.
- Every failure node identifier with its source locations and error cause.
- Environment-suspect failures kept in the failed count with the observed evidence quoted.
- Explicit scope limits: no files changed, no other tests ran, and no regression attribution was confirmed.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A shared host worktree | One exact read-only `pytest` command over 16 modules with a permissive ambient umask | 1606 selected, 1594 passed, 11 failed, 1 xfailed, and 1 warning in 520.60s. Seven failures stopped at temporary-path mode or storage-record checks with a group-writable created directory, one at an unavailable ephemeral port lease, and three at previous-release fixture mismatches. No files changed and no other tests ran. See [notes](bounded-test-report-environment-suspects.notes.md). |

## References

- [Extract test failures](extract-test-failures.md) — log parsing and failure report structure.
- [Run tests](run-tests.md) — exact command execution and result counts.
- [Local test environment guard divergence](local-test-env-guard-divergence.md) — controlled rerun workflow when rerunning is authorized.
- [Local test environment involuntary ancestor](local-test-env-involuntary-ancestor.md) — rejected ancestor outside writable scope.
- [Previous-release test with synthesized input](previous-release-test-synthesized-input.md) — trace a compatibility input before a rollback verdict.
- [Local failure set baseline diff](local-failure-set-baseline-diff.md) — compare failure sets when a baseline is authorized.
