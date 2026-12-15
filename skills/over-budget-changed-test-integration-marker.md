---
name: over-budget-changed-test-integration-marker
description: "Use when a changed test in CI exceeds the per-test execution time budget and the budget check fails naming that test, or when a change to module-level test helpers, constants, or imports makes the check treat every test in the module as changed. Triage each test, mark it with an integration(reason=...) marker that records the measured duration and why it genuinely exercises the production path, or fix the test instead of the budget. Never raise the threshold, suppress the check, or mark tests that are not over budget."
category: testing
date: 2026-12-09
version: "1.1.0"
user-invocable: false
tags: [ci, test-budget, integration-marker, pytest, changed-test, module-context, duplicate-marker, triage]
---

# Over-Budget Changed Tests: Integration Marker Triage

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-09 |
| **Objective** | Fix a failing per-test execution time budget check for a changed test, or for a module-wide changed set, without weakening the gate. |
| **Outcome** | Successful — the check fails on a changed test that exceeds the threshold; the fix is to classify the test and either mark it with a measured duration reason or repair the test. |

## When to Use

- A changed test in a pull request exceeds the configured per-test time budget, and the budget check fails and names the specific test.
- A change edits or deletes module-level test helpers, fixtures, constants, or imports, and the budget check then reports many or all tests in that module as changed.
- You consider one module-level marker to cover many tests at once.
- The failing check reports measured durations alongside the marker state of each changed test.
- You must decide between "slow because it genuinely exercises the production path" and "slow because of unjustified setup".

## The Exception Pattern

A CI budget job checks only **changed tests** (tests whose definitions are in the diff) against the configured threshold. Each test that exceeds the threshold must carry a valid integration marker whose reason records the measured duration and the reason for the cost. An unmarked over-budget test fails the check. An under-budget test is not marked, even if the suite is otherwise healthy.

The marker is the test framework's own integration marker (for example, `@pytest.mark.integration(reason="...")`). It is a declaration by the author that the test deliberately exercises the production path, not an exception to the budget.

## Module Context Widens the Changed Set

A changed test is not only a test whose body changed. The budget check also compares the module-level nodes that the tests use: imports, constants, fixtures, and helper functions. When one of those nodes changes, the check classifies **every test in the module** as changed, even when each test body is byte-identical.

This has three consequences:

1. **The fix covers the whole module.** When the check names all tests in one module, mark every unmarked test in that module that exceeds the threshold. The "mark only the named test" rule applies when the changed set is one definition, not when a module-level node changed.
2. **A module-level marker can be invalid.** A module-level `pytestmark` adds one marker to every test, including tests that already have a per-test marker. The evidence plugin requires exactly one integration marker for each test and records a duplicate as invalid. The check then fails for those tests.
3. **Mark only the unmarked over-budget tests.** Add per-test markers to the tests that lack one. Keep the existing markers and their reasons. Do not mark under-budget tests to reach a count.

## Verified Workflow

### Quick Reference

```python
@pytest.mark.integration(reason="drives the production path end to end (~2.4 s)")
def test_some_full_path_check(...):
    ...
```

```text
One module-level node changed?   every test in the module is a changed test
Module-level marker?             invalid when any test already has a marker
Duplicate markers?               the evidence records them as invalid
Fix?                             per-test markers on the unmarked over-budget tests
Verify?                          module run with the evidence plugin, then the budget check
```

### Suggested Approach

1. Read the failing check. It names the over-budget changed tests and their measured durations. If it names every test in one module, check whether the diff changes a module-level node. Note the durations; do not guess.
2. Classify each failing test:
   - **Genuinely exercises the production path** (for example a full gateway-mutation flow, a real replica render, or a cross-cutting test that cannot be split without losing the assertion): mark it with the integration marker. The reason string must carry the measured duration and the reason for the path (for example `"drives the production path end to end (~2.9 s)"`). Without the measured duration the marker carries no decision value.
   - **Slow because of unjustified setup** (a network call, a heavy fixture that does not need to run per test, duplicated work): fix the test. Move the expensive fixture to a narrower scope, split the test, or remove the redundancy. The budget check is the signal that the setup is unjustified; fix the source of the time, not the number.
   - **Slow because of a real bug or a real production bottleneck** (a measured slow path that should be fixed): report the finding. Do not mark it. A marked test hides the signal.
3. Apply the marker to the specific test that the check named. Do not re-mark or re-mark tests that are under budget. Do not raise the threshold, suppress the check, relax the assertion, or add an exemption file. The budget check is a gate; the fix is classification.
4. Re-run the changed-test budget check. It must pass for the changed tests. If it still fails, the marker reason is likely missing the measured duration or the test is genuinely not exempted; re-classify.
5. Record the command and the result. State what the check reported before and after the marker, and whether the check passed.
6. For a module-wide changed set, enumerate the module's tests and their marker states. Mark the unmarked over-budget tests, then run the module with the execution-evidence plugin to produce a manifest. Run the budget check with that manifest and the base reference. It must pass with a changed set equal to the module's test count, no missing record, and no duplicate marker.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------ | -------------- | ------------- | -------------- |
| Raise the threshold | Bump the per-test time budget so the test passes | Weakens the gate; hides every genuinely slow test, including this one | Fix the test or mark it honestly |
| Suppress or skip the check | Disable or bypass the budget job for this change | The gate was removed instead of the classification done | Never bypass; classify the named test |
| Generic marker reason | `integration(reason="it is slow")` | The check validates the marker state only loosely; the reason records nothing about the decision, and the marker can read as a rubber stamp | Reason must carry the measured duration and the production-path reason |
| Mark tests that are under budget | Mark every adjacent test as integration | False signal; hides real bloat and misstates what the check measures | Mark only the specific named test |
| Fix the budget to pass | Change the recorded measurement (timing noise, discarded evidence) | Fabricated evidence; the check must not be bypassed | Measure the duration honestly; if it is not reproducible, say so |
| One module-level marker for all tests | Add `pytestmark = pytest.mark.integration(reason=...)` to cover the module | Tests that already carried a per-test marker then had two markers, the evidence plugin recorded each duplicate as invalid, and the check still failed | Add per-test markers to the unmarked over-budget tests and keep the existing reasons |
| Treat a module-wide report as one test | Mark the first test that the check named and stop | A changed module-level node puts every test in the module in the changed set, so the remaining over-budget tests still failed | When a module-level node changes, enumerate the whole module changed set |

## Results & Parameters

### Configuration

- Threshold: the per-test execution time budget is set in the repository's CI configuration (commonly about 2.0 seconds). Do not change it to pass a specific test.
- Marker: the test framework's integration marker with a `reason=` payload (for pytest, `@pytest.mark.integration(reason="...")`). Use one marker for each test.
- Scope: changed tests only. The budget check classifies changed test definitions against the diff base, so an untouched slow test is not in scope and is not the fix target, unless a module-level node in its module changed. In that case every test in the module is in scope.
- Evidence: the check reports per-test measured durations and the marker state for each changed test.

### Expected Output

- The changed-test budget check passes.
- Each marked test records the measured duration and the production-path reason.
- The classification of each over-budget test (mark vs fix vs report) is recorded in the commit message or the pull request body.
- For a module-wide changed set, the changed definition count equals the module's test count, no test carries a duplicate marker, and the missing count is zero.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Not rendered here | Recorded in the commit message | Authored in triage of a real over-budget changed-test failure. The technique was demonstrated on a real failing budget check in the same session; no merge evidence yet. No project names, paths, issue identifiers, or hostnames are recorded here. |
| An isolated checkout | Budget failure after a test-helper deletion made a whole module changed; the module-wide marker fix was verified with the evidence plugin and the budget check | [Notes](over-budget-changed-test-integration-marker.notes.md) — the duplicate-marker rule and the module-wide changed set were measured on a real pull request. |

## References

- Test-framework integration marker documentation (framework-specific).
- The repository's CI budget-check configuration and threshold documentation.
- [Notes](over-budget-changed-test-integration-marker.notes.md) for the check mechanism detail.
