---
name: over-budget-changed-test-integration-marker
description: "Use when a changed test in CI exceeds the per-test execution time budget and the budget check fails naming that test or one of its parameter nodes, when a change to module-level test helpers, constants, or imports makes the check treat every test in the module as changed, when a shared module- or session-scoped fixture's setup time is recorded on the first changed test that requests it, or when one run fails the budget in many unrelated modules at once. Triage each test definition, mark it with an integration(reason=...) marker that records the measured duration and why it genuinely exercises the production path, or fix the test instead of the budget. When the named tests are in many unrelated modules or their durations cluster near the threshold, compare the durations with a comparison run before classifying: a uniform shift is runner variance, and a spike in one module is a real cost change. Never raise the threshold, suppress the check, or mark unrelated tests that are not over budget."
category: testing
date: 2026-12-09
version: "1.3.0"
user-invocable: false
tags: [ci, test-budget, integration-marker, pytest, changed-test, module-context, parametrized-test, marker-scope, duplicate-marker, shared-fixture-setup, triage, cross-run-comparison, threshold-variance]
---

# Over-Budget Changed Tests: Integration Marker Triage

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-09 |
| **Objective** | Fix a failing per-test execution time budget check for a changed test, a parametrized definition, a module-wide changed set, a shared fixture setup attributed to the first consumer, or a mass failure that may be a uniform runner shift, without weakening the gate. |
| **Outcome** | Successful — the check fails on a changed test that exceeds the threshold; the fix is to classify the test and either mark it with a measured duration reason or repair the test. A marker applies to the test definition, so one marker covers every parameter case of a parametrized test. A shared module- or session-scoped fixture setup is recorded on the first changed test that requests it, so a production-path fixture is classified across its changed consumers. A mass failure across unrelated modules is first attributed by comparing durations across runs: a uniform shift is runner variance, and a localized spike is a real cost change. |

## When to Use

- A changed test in a pull request exceeds the configured per-test time budget, and the budget check fails and names the specific test.
- The check names one parameter node of a changed parametrized test, such as `test_name[case]`, or successive runs name different parameter nodes of the same definition because durations vary near the threshold.
- A change edits or deletes module-level test helpers, fixtures, constants, or imports, and the budget check then reports many or all tests in that module as changed.
- A changed test fails the budget because its measured duration includes the setup of a module- or session-scoped fixture shared with other changed tests, while its own body is fast.
- One run fails the budget in many unrelated modules at once, or the named durations cluster just above the threshold.
- You must decide whether a mass failure is a uniform runner shift or a real cost change before you classify the tests.
- You consider one module-level marker to cover many tests at once.
- The failing check reports measured durations alongside the marker state of each changed test.
- You must decide between "slow because it genuinely exercises the production path" and "slow because of unjustified setup".

## The Exception Pattern

A CI budget job checks only **changed tests** (tests whose definitions are in the diff) against the configured threshold. Each test that exceeds the threshold must carry a valid integration marker whose reason records the measured duration and the reason for the cost. An unmarked over-budget test fails the check. An unrelated under-budget separate test definition is not marked, even if the suite is otherwise healthy. A parameter sibling of an over-budget parametrized definition receives the same marker because the marker attaches to the function; this is not a separate marking decision.

The marker is the test framework's own integration marker (for example, `@pytest.mark.integration(reason="...")`). It is a declaration by the author that the test deliberately exercises the production path, not an exception to the budget.

The measured duration is the sum of the setup, call, and teardown phases. A module- or session-scoped fixture runs its setup once, and the execution record assigns that setup time to the first test that requests the fixture. When several changed tests share the fixture, the test named as over budget can change with selection order or sharding.

## Parametrized Test Definitions and Marker Scope

The budget check classifies changed test definitions, then matches each definition to every selected node whose ID is the definition name or starts with `<definition>[`. For a parametrized test, the marker sits on the test function and applies to every parameter case. You cannot mark one parameter case alone. When one or more cases exceed the threshold, mark the function once; all sibling cases then carry that marker.

Per-node durations vary. One run can name one over-budget parameter node and a later run can name several other nodes of the same or other changed definitions. Group violations by definition name before editing, and classify every changed definition that can exceed the threshold in one pass. Do not chase each node ID one at a time.

For separate non-parametrized test definitions, mark only the test that exceeds the threshold, unless they share a production-path fixture whose setup is attributed to the first consumer (see below).

The evidence check requires exactly one integration marker with a non-empty reason string. In an observed repository, the check did not parse a duration from the reason, so a marker without a measured duration passed. Record the measured duration in the reason as decision evidence, but confirm the local validator and do not assume a missing duration fails the gate.

## Module Context Widens the Changed Set

A changed test is not only a test whose body changed. The budget check also compares the module-level nodes that the tests use: imports, constants, fixtures, and helper functions. When one of those nodes changes, the check classifies **every test in the module** as changed, even when each test body is byte-identical.

This has three consequences:

1. **The fix covers the whole module.** When the check names all tests in one module, mark every unmarked test in that module that exceeds the threshold. The "mark only the named test" rule applies when the changed set is one definition, not when a module-level node changed.
2. **A module-level marker can be invalid.** A module-level `pytestmark` adds one marker to every test, including tests that already have a per-test marker. The evidence plugin requires exactly one integration marker for each test and records a duplicate as invalid. The check then fails for those tests.
3. **Mark only the unmarked over-budget tests.** Add per-test markers to the tests that lack one. Keep the existing markers and their reasons. Do not mark unrelated under-budget tests to reach a count. For a shared fixture whose setup is recorded on the first consumer, use the fixture rule below.

## Shared Fixture Setup and First-Consumer Attribution

The measured duration of a test is the sum of its setup, call, and teardown phases. A module- or session-scoped fixture runs setup once, and the execution record assigns that setup time to the first test that requests the fixture. That test can exceed the threshold even when its own body is fast.

When several changed tests share the fixture, selection order, sharding, and filtered runs decide which consumer is first and receives the setup cost. One run can name one consumer, and a later run can name another. Classify the fixture's consumers together:

- **Production-path fixture setup.** If the fixture setup genuinely exercises the production path, mark every unmarked changed test that uses the fixture in one pass. This is the shared-fixture exception to marking only the test named by the current run. Do not mark unrelated tests in the module.
- **Unjustified fixture setup.** If the setup cost is not justified, fix the fixture setup or its scope instead of marking consumers.
- **Existing markers.** Keep each existing marker and reason. Do not add a second marker to a test that already has one.

## Cross-Run Variance Diagnosis

One run can fail the budget in many unrelated modules because the runner got slower, not because the tests got slower. Per-test durations include host load, and a uniform shift moves definitions that sit near the threshold across the line. The shift is run-level: it appears in unrelated modules in the same run.

Before you classify a mass failure:

1. Compare the named durations with a comparison run: an earlier manifest of the same suite, a re-run, or a run on the base revision.
2. **Uniform shift.** The named definitions in unrelated modules are slower by a similar amount than in the comparison run, and they sat near the threshold before. The run environment changed, not the tests. Classify the named tests with the normal rule: mark the ones that genuinely exercise the production path, fix the ones with unjustified setup. Do not open a per-module regression hunt; the extra time is not in the code.
3. **Localized spike.** One definition is far slower than its own recorded durations while its module siblings are stable. That is a real cost change in one place. Investigate that module before you mark anything; a marked test hides the signal.
4. A duration near the threshold is not stable evidence of a change between runs. Re-measure before you conclude that one definition got slower or faster.

A variance attribution does not change the marking rules. You still never raise the threshold, suppress the check, or mark a test that is not over budget.

## Verified Workflow

### Quick Reference

```python
@pytest.mark.integration(reason="drives the production path end to end (~2.4 s)")
def test_some_full_path_check(...):
    ...

@pytest.mark.integration(reason="projects every seed launch script (~2.4 s)")
@pytest.mark.parametrize("model", MODELS)
def test_every_seed_launch(model):
    ...
```

```text
One module-level node changed?   every test in the module is a changed test
Module-level marker?             invalid when any test already has a marker
Duplicate markers?               the evidence records them as invalid
Fix?                             per-test markers on the unmarked over-budget tests
Parametrized node over budget?   group nodes by definition; mark the function once
Shared fixture over budget?      setup is on the first consumer; mark all unmarked changed consumers
Mass violations, many modules?   compare durations with a comparison run first
Uniform shift across the run?    runner variance; classify the named tests, no regression hunt
Localized spike in one module?   real cost change; investigate that module first
Verify?                          module run with the evidence plugin, then the budget check
```

### Suggested Approach

1. Read the failing check. It names the over-budget changed tests and their measured durations. If a node ID ends in `[...]`, strip the parameter suffix and group all nodes by definition name. If it names every test in one module, check whether the diff changes a module-level node. If the named test body is fast, check whether its time includes a shared module- or session-scoped fixture setup. If the failure names definitions in many unrelated modules, or the named durations cluster near the threshold, apply the cross-run variance diagnosis before you classify. Note the durations; do not guess.
2. Classify each failing test definition:
   - **Genuinely exercises the production path** (for example a full gateway-mutation flow, a real replica render, or a cross-cutting test that cannot be split without losing the assertion): mark it with the integration marker. The reason string must carry the measured duration and the reason for the path (for example `"drives the production path end to end (~2.9 s)"`). Without the measured duration the marker carries no decision value. For a parametrized function, one marker covers every parameter case; accept the sibling markers as part of the same decision. For a shared module- or session-scoped fixture whose setup genuinely exercises the production path, mark every unmarked changed consumer of the fixture.
   - **Slow because of unjustified setup** (a network call, a heavy fixture that does not need to run per test, duplicated work): fix the test. Move shared setup to a broader-scope fixture when appropriate, split the test, or remove the redundancy. The budget check is the signal that the setup is unjustified; fix the source of the time, not the number.
   - **Slow because of a real bug or a real production bottleneck** (a measured slow path that should be fixed): report the finding. Do not mark it. A marked test hides the signal.
3. Apply the marker to the changed test definition once. Do not try to mark one parameter node alone. Do not mark unrelated tests that are under budget. For a shared fixture whose setup genuinely exercises the production path, mark each unmarked changed consumer as described above. Do not raise the threshold, suppress the check, relax the assertion, or add an exemption file. The budget check is a gate; the fix is classification.
4. Re-run the changed-test budget check. It must pass for the changed tests. If a later run names a different parameter node of a definition that you already marked, confirm that the marker state is valid; runner timing varies around the threshold. If a later run names a different unmarked consumer of a shared fixture, mark that consumer and check every other changed consumer of the same fixture in one pass. If it names an unmarked definition, triage that definition too. Review all changed parametrized definitions in one pass instead of editing one node at a time.
5. Record the command and the result. State what the check reported before and after the marker, and whether the check passed.
6. For a module-wide changed set, enumerate the module's tests and their marker states. Mark the unmarked over-budget tests and every unmarked changed consumer of a production-path shared fixture, then run the module with the execution-evidence plugin to produce a manifest. Run the budget check with that manifest and the base reference. It must pass with a changed set equal to the module's test count, no missing record, and no duplicate marker.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------ | -------------- | ------------- | -------------- |
| Raise the threshold | Bump the per-test time budget so the test passes | Weakens the gate; hides every genuinely slow test, including this one | Fix the test or mark it honestly |
| Suppress or skip the check | Disable or bypass the budget job for this change | The gate was removed instead of the classification done | Never bypass; classify the named test |
| Generic marker reason | `integration(reason="it is slow")` | The check validates the marker state only loosely; the reason records nothing about the decision, and the marker can read as a rubber stamp | Reason must carry the measured duration and the production-path reason |
| Mark tests that are under budget | Mark every adjacent test as integration | False signal; hides real bloat and misstates what the check measures | Mark only the specific named test, or the changed consumers of a production-path shared fixture; do not mark unrelated tests |
| Fix the budget to pass | Change the recorded measurement (timing noise, discarded evidence) | Fabricated evidence; the check must not be bypassed | Measure the duration honestly; if it is not reproducible, say so |
| One module-level marker for all tests | Add `pytestmark = pytest.mark.integration(reason=...)` to cover the module | Tests that already carried a per-test marker then had two markers, the evidence plugin recorded each duplicate as invalid, and the check still failed | Add per-test markers to the unmarked over-budget tests and keep the existing reasons |
| Treat a module-wide report as one test | Mark the first test that the check named and stop | A changed module-level node puts every test in the module in the changed set, so the remaining over-budget tests still failed | When a module-level node changes, enumerate the whole module changed set |
| Mark only one consumer of a shared fixture | Mark the one unmarked test named by the failing run and stop | The setup of a module- or session-scoped fixture is recorded on the first test that requests it; another changed consumer can be first in a different selection or shard and fail the budget | When the fixture setup exercises the production path, mark every unmarked changed consumer in one pass |
| Mark one parameter case | Try to attach a marker to one node of a parametrized test | The marker is a decorator on the test definition; it applies to every parameter case, and there is no per-node marker in the evidence | Group parameter nodes by definition and mark the function once |
| Chase each reported parameter case | Mark only the first node named by the check, then wait for a later run | Runner timing varies around the threshold; a later run named several other parameter nodes in changed definitions, so the budget failed again | Group node IDs by definition prefix and classify all changed parametrized definitions in one pass |
| Assume a missing duration fails the check | Omit the measured duration from the marker reason and expect the gate to reject it | In the observed checker, one marker with a non-empty reason was valid; the duration was not parsed | Record the duration for decision value, but confirm the local validator instead of assuming it rejects a missing duration |
| Hunt a regression in every named module | Open a per-module slowdown hunt after one run failed the budget in many unrelated modules | The named tests had not changed cost; the whole run had shifted uniformly near the threshold | Compare durations with a comparison run first: a uniform shift is runner variance, a localized spike is a real cost change |

## Results & Parameters

### Configuration

- Threshold: the per-test execution time budget is set in the repository's CI configuration (commonly about 2.0 seconds). Do not change it to pass a specific test.
- Marker: the test framework's integration marker with a `reason=` payload (for pytest, `@pytest.mark.integration(reason="...")`). Use one marker on each changed test definition.
- Duration: measured test duration includes the setup, call, and teardown phases. A module- or session-scoped fixture setup is recorded on the first test that requests it in the run.
- Scope: changed tests only. The budget check classifies changed test definitions against the diff base and matches each definition to its parameter nodes. An untouched slow test is not in scope and is not the fix target, unless a module-level node in its module changed. A parametrized definition puts every parameter case in scope; one marker covers all of them. When changed tests share a fixture whose setup genuinely exercises the production path, every unmarked changed consumer of that fixture is a marking target.
- Evidence: the check reports per-node measured durations (setup, call, and teardown) and the marker state for each changed test node or definition.
- Variance: per-test durations shift between runs on comparable runners; the observed run-level shift reached about one second. A duration near the threshold is not stable evidence of a change between runs.

### Expected Output

- The changed-test budget check passes.
- Each marked test definition records the measured duration and the production-path reason; every parameter node of a marked parametrized definition reports a valid marker.
- When changed tests share a production-path fixture, every changed test that uses the fixture carries a valid marker.
- The classification of each over-budget test (mark vs fix vs report) is recorded in the commit message or the pull request body.
- For a module-wide changed set, the changed definition count equals the module's test count, no test carries a duplicate marker, and the missing count is zero.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Not rendered here | Recorded in the commit message | Authored in triage of a real over-budget changed-test failure. The technique was demonstrated on a real failing budget check in the same session; no merge evidence yet. No project names, paths, issue identifiers, or hostnames are recorded here. |
| An isolated checkout | Budget failure after a test-helper deletion made a whole module changed; the module-wide marker fix was verified with the evidence plugin and the budget check | [Notes](over-budget-changed-test-integration-marker.notes.md) — the duplicate-marker rule and the module-wide changed set were measured on a real pull request. |
| An isolated checkout | Changed parametrized tests: one run named one over-budget node; a later run named other parameter nodes in changed definitions; per-function markers made all nodes valid and the check passed | [Notes](over-budget-changed-test-integration-marker.notes.md) — parameter-node matching, marker scope, and reason validation were measured on real CI runs. |
| An isolated checkout | Module-wide changed set exposed a shared module-scoped fixture setup recorded on the first changed consumer (about 2.3 s); marking every unmarked consumer passed the budget check | [Notes](over-budget-changed-test-integration-marker.notes.md) — shared fixture setup attribution was measured on a real CI run. |
| An isolated checkout | One run failed the budget in unrelated modules; the named durations clustered near the threshold; a comparison run showed a uniform run-level shift; per-test markers on the tests that genuinely exercise the production path passed the check | [Notes](over-budget-changed-test-integration-marker.notes.md) — the cross-run variance diagnosis and the marker fix were measured on real CI runs. |

## References

- Test-framework integration marker documentation (framework-specific).
- The repository's CI budget-check configuration and threshold documentation.
- [Notes](over-budget-changed-test-integration-marker.notes.md) for the check mechanism detail.
