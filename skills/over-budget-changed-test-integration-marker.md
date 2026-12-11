---
name: over-budget-changed-test-integration-marker
description: "Use when a changed test in CI exceeds the per-test execution time budget and the budget check fails naming that test. Triage the test, mark it with an integration(reason=...) marker that records the measured duration and why it genuinely exercises the production path, or fix the test instead of the budget. Never raise the threshold, suppress the check, or mark tests that are not over budget."
category: testing
date: 2026-12-09
version: "1.0.0"
user-invocable: false
tags: [ci, test-budget, integration-marker, pytest, changed-test, triage]
---

# Over-Budget Changed Tests: Integration Marker Triage

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-09 |
| **Objective** | Fix a failing per-test execution time budget check for a changed test without weakening the gate. |
| **Outcome** | Successful — the check fails on a changed test that exceeds the threshold; the fix is to classify the test and either mark it with a measured duration reason or repair the test. |

## When to Use

- A changed test in a pull request exceeds the configured per-test time budget, and the budget check fails and names the specific test.
- The failing check reports measured durations alongside the marker state of each changed test.
- You must decide between "slow because it genuinely exercises the production path" and "slow because of unjustified setup".

## The Exception Pattern

A CI budget job checks only **changed tests** (tests whose definitions are in the diff) against the configured threshold. Each test that exceeds the threshold must carry a valid integration marker whose reason records the measured duration and the reason for the cost. An unmarked over-budget test fails the check. An under-budget test is not marked, even if the suite is otherwise healthy.

The marker is the test framework's own integration marker (for example, `@pytest.mark.integration(reason="...")`). It is a declaration by the author that the test deliberately exercises the production path, not an exception to the budget.

## Verified Workflow

### Quick Reference

```python
@pytest.mark.integration(reason="drives the production path end to end (~2.4 s)")
def test_some_full_path_check(...):
    ...
```

### Suggested Approach

1. Read the failing check. It names the over-budget changed test(s) and their measured durations. Note the duration; do not guess.
2. Classify each failing test:
   - **Genuinely exercises the production path** (for example a full gateway-mutation flow, a real replica render, or a cross-cutting test that cannot be split without losing the assertion): mark it with the integration marker. The reason string must carry the measured duration and the reason for the path (for example `"drives the production path end to end (~2.9 s)"`). Without the measured duration the marker carries no decision value.
   - **Slow because of unjustified setup** (a network call, a heavy fixture that does not need to run per test, duplicated work): fix the test. Move the expensive fixture to a narrower scope, split the test, or remove the redundancy. The budget check is the signal that the setup is unjustified; fix the source of the time, not the number.
   - **Slow because of a real bug or a real production bottleneck** (a measured slow path that should be fixed): report the finding. Do not mark it. A marked test hides the signal.
3. Apply the marker to the specific test that the check named. Do not re-mark or re-mark tests that are under budget. Do not raise the threshold, suppress the check, relax the assertion, or add an exemption file. The budget check is a gate; the fix is classification.
4. Re-run the changed-test budget check. It must pass for the changed tests. If it still fails, the marker reason is likely missing the measured duration or the test is genuinely not exempted; re-classify.
5. Record the command and the result. State what the check reported before and after the marker, and whether the check passed.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------ | -------------- | ------------- | -------------- |
| Raise the threshold | Bump the per-test time budget so the test passes | Weakens the gate; hides every genuinely slow test, including this one | Fix the test or mark it honestly |
| Suppress or skip the check | Disable or bypass the budget job for this change | The gate was removed instead of the classification done | Never bypass; classify the named test |
| Generic marker reason | `integration(reason="it is slow")` | The check validates the marker state only loosely; the reason records nothing about the decision, and the marker can read as a rubber stamp | Reason must carry the measured duration and the production-path reason |
| Mark tests that are under budget | Mark every adjacent test as integration | False signal; hides real bloat and misstates what the check measures | Mark only the specific named test |
| Fix the budget to pass | Change the recorded measurement (timing noise, discarded evidence) | Fabricated evidence; the check must not be bypassed | Measure the duration honestly; if it is not reproducible, say so |

## Results & Parameters

### Configuration

- Threshold: the per-test execution time budget is set in the repository's CI configuration (commonly about 2.0 seconds). Do not change it to pass a specific test.
- Marker: the test framework's integration marker with a `reason=` payload (for pytest, `@pytest.mark.integration(reason="...")`).
- Scope: changed tests only. The budget check classifies changed test definitions against the diff base, so an untouched slow test is not in scope and is not the fix target.
- Evidence: the check reports per-test measured durations and the marker state for each changed test.

### Expected Output

- The changed-test budget check passes.
- Each marked test records the measured duration and the production-path reason.
- The classification of each over-budget test (mark vs fix vs report) is recorded in the commit message or the pull request body.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Not rendered here | Recorded in the commit message | Authored in triage of a real over-budget changed-test failure. The technique was demonstrated on a real failing budget check in the same session; no merge evidence yet. No project names, paths, issue identifiers, or hostnames are recorded here. |

## References

- Test-framework integration marker documentation (framework-specific).
- The repository's CI budget-check configuration and threshold documentation.
- [Notes](over-budget-changed-test-integration-marker.notes.md) for the check mechanism detail.
