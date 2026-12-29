---
name: testing-non-vacuous-regression-guards-behavior-unchanged
license: BSD-3-Clause
description: "Assess whether regression guards distinguish meaningful behavior changes when the implementation stays unchanged; use discriminating inputs and optional mutation checks. When an upstream validation layer rejects the same invalid input first, bind the guard test to the layer that owns the decision. When the guarded branch selects between two derivation rules, choose a fixture where the two rules produce different values. When a review-helper default selects the guarded branch or its root set, verify that the fixture pins the production root explicitly. When an earlier guard in the same function consumes the fixture value, choose a reachable value that reaches the branch under test and keep a separate test for the guard."
category: testing
date: 2026-11-24
version: "1.5.0"
user-invocable: false
verification: unverified
tags:
  - vacuous-test
  - regression-guard
  - negative-assertion
  - docstring-only
  - mutation-testing
  - sibling-asymmetry
  - layered-validation
  - rule-selection-guard
  - coincident-fixture
  - helper-default-selection
  - guard-sequence
  - fixture-reachability
  - test-targeting
  - planning
  - hephaestus
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/testing-non-vacuous-regression-guards-behavior-unchanged.history"
history-cleanup-date: "2026-09-20"
---

# Non-Vacuous Regression Guards (Behavior-Unchanged, Rule-Selection, and Layered-Validation Cases)

> **Warning:** This workflow has not been validated end-to-end. Treat as a
> hypothesis until CI confirms. It is a PLANNING-discipline learning derived
> from a plan that was revised after a reviewer NOGO but never executed — no
> tests were run, no mutations applied, no CI observed.
> Exception: the "Layered-validation targeting" and "Rule-selection
> discriminator" branches below were verified in operation with executed
> removal-and-rerun mutation checks. The "Helper-default selection" branch
> was found by static review of a shipping test and was not executed. The
> "Sequential-guard fixture reachability" branch was verified by a source
> trace and a focused test run.

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-06-27 |
| **Objective** | Turn a reviewer NOGO into a GO for a plan whose fix changes NO logic (documents an existing `format_type` fallback in `format_output`/`format_system_info`) but adds regression tests that could pass VACUOUSLY. |
| **Outcome** | Plan revised NOGO → (revised); the discipline below is what the reviewer demanded. NOT executed — the non-vacuity is argued, not demonstrated. |
| **Verification** | unverified (planning learning; no tests run, no mutations applied, no CI) |
| **History** | n/a (initial version) |

The triggering case (ProjectHephaestus issue #1509): document — not raise —
the silent `format_type` fallback in `format_output` (`hephaestus/cli/utils.py`)
and `format_system_info` (`hephaestus/system/info.py`). Because the fix only
adds a docstring `Raises:`/contract note and changes no branch, any "regression
guard" test simply re-encodes the behavior that already ships. The reviewer's
MAJOR finding was a **vacuous-test risk**: a test that asserts current behavior
without proving it would fail under a plausible mutation gates nothing.

## When to Use

- A fix changes NO logic — it documents an existing fallback, adds a docstring
  `Raises:` section, or clarifies a contract — and you add tests to "guard" the
  now-documented behavior.
- You wrote a docstring-only / doc-only fix whose regression tests could pass
  **vacuously** (they encode current behavior, so they are green from the start).
- A reviewer NOGOs a plan for claiming "no behavior change, so the tests encode
  the contract" **without** naming the mutation each test would catch.
- Your test asserts only a positive substring (e.g. `"name: hephaestus" in result`)
  and you need to make it discriminate the intended code path from siblings.
- You are tempted to propose a "wording alignment" doc edit to text that ALREADY
  states the contract (pure churn — a reviewer will flag it).
- More than one validation layer rejects the same invalid input, and the guard
  you must verify is in an earlier layer: a boundary-level test stays green even
  when you delete that guard, because an upstream validator refuses the input
  first.
- The guarded branch selects between two derivation rules — a budget rule and a
  fixed-count override, two scheduling or sizing formulas, two pricing tables.
  Your round-trip or end-to-end test passes on a fixture where both rules give
  the SAME value, so deleting the rule-selection guard changes nothing.
- The guarded branch depends on a root set or context that the shared test
  helper resolves from a default when the test omits an argument. A review
  found the test passing only because the default resolved a different store
  than the production call site, so the new guard never ran.
- The test claims to cover an age, freshness, or window-exit branch, but an
  earlier guard in the same function returns first for the fixture value. The
  store's check constraint or ingest validation also forbids that value, so
  the fixture cannot occur in operation.

## Verified Workflow

> **Warning:** Proposed, not verified. Derived from a revised plan that was
> never run; the non-vacuity claims below are argued, not demonstrated.

### Quick Reference

```text
For a behavior-UNCHANGED (docstring/doc-only) fix whose tests "guard" the contract:

1. MUTATION TABLE — for EACH new test, name the exact code mutation it would FAIL
   against. Put it in the plan: | Test | Asserts | Mutation it catches |.
   e.g. "if the else text-fallback became `raise ValueError`, bogus input → raises → test fails"
        "if the `== "json"` guard became `.lower() == "json"`, input `"JSON"` → emits JSON → test fails"

2. POSITIVE + NEGATIVE PAIR — never assert only a positive substring. Pair it with
   a DISCRIMINATING negative assertion that EXCLUDES the sibling paths:
        assert "name: hephaestus" in result   # weak alone (text AND table contain it)
        assert "{" not in result              # pins the TEXT branch, excludes json AND table

3. SIBLING-ASYMMETRY PROBE — find a real asymmetry between sibling functions and
   use it as a discriminator. Here format_output is case-SENSITIVE
   (`format_type == "json"`) while format_system_info is case-INSENSITIVE
   (`.lower() == "json"`). Feed `"JSON"` (wrong case) and assert it STILL falls
   back to text — fails if anyone "helpfully" switches format_output to `.lower()`.

4. CHEAP NON-VACUITY SPOT-CHECK (optional, NOT committed) — temporarily apply the
   mutation (change `== "json"` to `.lower() == "json"`), run the test, confirm it
   FAILS, revert. Lightweight alternative to a full mutmut run; gives the reviewer
   concrete evidence.

5. DOC-EDIT DELTA CHECK — before proposing any doc/wording edit, READ the current
   text. If it ALREADY states the contract, DROP the edit (no-op churn → NOGO).

6. LAYERED-VALIDATION TARGETING — when an upstream validator can reject the same
   input before the guarded layer runs, an end-to-end assertion passes for the
   WRONG reason. Bind the guard test to the layer that OWNS the decision (call
   the selection/classification function directly), then repeat the step-5
   spot-check against that guard to prove the test kills it.

7. RULE-SELECTION DISCRIMINATOR — when the guarded branch chooses between two
   computations, evaluate BOTH on the fixture before you trust the test. If they
   agree, the fixture cannot prove the guard. Pick parameters so the two values
   differ, and ASSERT the guarded computation's value in the test so a later
   change in its semantics fails at the premise. Then run the step-5 spot-check
   with the rule-selection guard removed.

8. HELPER-DEFAULT SELECTION — when the guarded branch or its root set comes
   from a helper default that the test omits, bind the test to the root the
   production call site passes. A default that resolves a different root than
   production keeps the branch dormant, so the test passes with the guard
   removed. If the unregistered case is itself a supported case, keep one test
   for it and name the case in the docstring.

9. SEQUENTIAL-GUARD FIXTURE REACHABILITY — trace the fixture through each
   earlier guard in the function before the branch under test. A non-positive
   guard consumes a negative fixture before an age comparison runs, and a
   storage CHECK such as `>= 0` forbids the value in production. Use the
   nearest reachable value on the far side of the target boundary (for
   example, a positive stale epoch older than the window). Keep one named test
   for the guard itself.
```

### Detailed Steps

1. **Recognise the trap.** A behavior-unchanged fix produces tests that are GREEN
   from the first run. That is the opposite of RED-GREEN TDD, where a new test
   first fails. Green-from-the-start tests can be vacuous: they may assert
   something that is true regardless of the branch you intend to guard.

2. **Reason about a discriminating failure.** Identify a realistic behavior change
   each proposed guard should catch. Strengthen redundant or vacuous assertions.
   A mutation table can make a complex review easier; it is not a required artifact.

3. **Add a discriminating negative assertion.** A positive substring is satisfied
   by multiple renderings (text, a mis-rendered table, etc.). Add a negative
   assertion that is true ONLY for the path you mean to pin. For the text
   fallback, `assert "{" not in result` excludes the JSON rendering AND a
   `{...}`-style table dump. The positive+negative PAIR is what makes the test
   non-vacuous.

4. **Exploit a sibling asymmetry as a probe.** When two sibling functions handle
   the same selector differently, that difference is a free discriminator. Feed
   the input that only one of them treats specially (here `"JSON"` — accepted by
   the case-insensitive sibling, rejected by the case-sensitive one) and assert
   the case-sensitive function STILL falls back. The test now fails the moment
   someone homogenises the two. Hunt for these asymmetries — they are gold for
   non-vacuous assertions.

5. **Offer the manual spot-check.** Apply one mutation by hand, run the single
   test, confirm RED, revert. Do NOT commit the mutation. This is the cheap
   stand-in for a mutation-testing tool and the most persuasive evidence you can
   hand a reviewer.

6. **Verify there is a real doc delta.** Read the existing docstring(s). Only the
   docstring with a genuine gap needs editing. Do not propose "consistency"/
   "wording alignment" edits to text that already documents the contract — that
   is materially identical churn and a reviewer will (correctly) flag it.

7. **Prove the two rules differ on the fixture.** When the code under test picks
   between two derivation rules, a passing end-to-end test proves the pipeline
   works, not that the selection guard does. Write down the value each rule
   produces for the fixture. If the values are equal, the guard is unobservable:
   change one input so the values differ, and assert the guarded rule's value
   directly in the test. That assertion also fails loudly if someone later
   changes the rule's semantics, instead of silently re-vacuuming the test.

8. **Pin the branch input to the production value.** A shared helper that
   resolves a missing argument from a default can select the guarded root set,
   branch, or registry. When the test omits the argument, the default decides
   which side of the guard the fixture exercises. Resolve the helper default
   against the production call site. If they differ, the test can pass while
   the guard never runs. Pass the production value explicitly, or keep a
   separate test for the default's own case and say which case the test pins.
   Do not count the test as coverage for the guarded branch until you know the
   branch executed.

9. **Trace the fixture to the branch under test.** Read the guards in order.
   Stop at the first guard that returns for the fixture. A non-positive guard
   before an age comparison consumes a negative fixture, so the age branch
   never runs. Compare the value with the producer and storage constraints
   (ingest clamp, column CHECK, schema minimum). A value that the store cannot
   hold proves a state that cannot occur in operation. Choose the nearest
   reachable value that still crosses the boundary. Give each guard its own
   named test, and do not rely on a comment to close the gap.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Positive-only assertion | Guarded the text fallback with only `assert "name: hephaestus" in result` | Vacuous: the substring also appears in a (mis-rendered) table and is not unique to the text branch, so the test passes regardless of which path ran | Pair every positive substring with a DISCRIMINATING negative assertion (`assert "{" not in result`) that excludes the sibling paths |
| No-op "wording alignment" doc edit | Proposed editing `info.py:237-239` for "cross-function consistency" with `format_output` | The `format_system_info` docstring ALREADY documented the fallback — the edit was materially identical churn; reviewer flagged it as a redundant no-op | READ the current text first; if it already states the contract, DROP the edit. The real gap was ONLY `format_output`'s docstring |
| "No behavior change so tests encode the contract" | Asserted the regression tests guard the documented behavior without naming what each would catch | Behavior-unchanged tests are green from the start and can pass vacuously; an un-proven "they encode the contract" claim gates nothing → reviewer NOGO | For EACH test, name the exact mutation it would FAIL against, in a Test \| Asserts \| Mutation table, so the reviewer can verify discrimination |
| Boundary-level guard assertion under layered validation | Asserted only the end-to-end delivery error for an earlier selection guard | An upstream validator rejected the same input first, so the test passed with the guard deleted — mis-targeted, not vacuous | Remove the guard to expose the masking; assert on the layer that owns the decision, then repeat the mutation spot-check against that guard |
| Round trip on a coincident fixture | Wrote a plan with a fixed count of 2 and ran it through a budget rule whose parameters also produced 2 shards; the comment claimed the budget "would pick one shard" | The two rules agreed on the fixture, so deleting the rule-selection guard left the test green. A reviewer found this after merge, and the guard's removal would have reached production untested | Compute both rules' outputs for the fixture. Choose parameters where they differ (a large budget gives 1, the fixed count is 2) and assert the budget-derived value in the test |
| Helper-default root in a store-selection test | A test omitted the admin-root argument of the shared authoring helper; the new cross-root selection guard never ran | The helper default resolved the deployment's live root while the fixture staged models under the test root, so the guard's root sets stayed equal and the test passed with the guard removed | Bind the test to the root the production call site passes; when the default's own case is supported, keep a named test for it instead |
| Window-exit test with a negative fixture | Named the test for the age window but fed a negative epoch; the non-positive guard returned first and the column CHECK `>= 0` forbade the value | The test exercised only the earlier guard, so the age-exit branch had no test while the suite stayed green | Use a positive stale value on the far side of the window, and keep a separate named test for the guard |

## Results & Parameters

### Per-test mutation table (the artifact that turns NOGO → GO)

Use a table when it clarifies the intended failure cases. Rows explain the reasoning;
executed checks provide evidence that a test detects the mutation.

| Test | Asserts | Mutation it catches |
|------|---------|---------------------|
| Unknown `format_type` falls back to text | `"name: hephaestus" in result` AND `"{" not in result` | If the `else` text-fallback branch were replaced with `raise ValueError`, the bogus-input case raises → test fails |
| Case-sensitive `format_output` rejects `"JSON"` | Output is the TEXT rendering, NOT json (`"{" not in result`) | If the `== "json"` guard became `.lower() == "json"`, input `"JSON"` would emit JSON → `"{" not in result` fails |
| `format_output` emits JSON only for exact `"json"` | `"{" in result` for `format_type="json"` | If the guard were removed/inverted, JSON path would not fire → assertion fails |

### Positive + negative assertion pattern

```python
# WEAK — vacuous: "name: hephaestus" appears in text AND in a mis-rendered table.
result = format_output(data, format_type="bogus")
assert "name: hephaestus" in result

# STRONG — positive pins the value, negative EXCLUDES the json (and {...} table) path.
result = format_output(data, format_type="bogus")
assert "name: hephaestus" in result   # positive: value is present
assert "{" not in result              # negative: NOT the json/{...} rendering
```

### Sibling-asymmetry discriminator probe

```python
# format_output is case-SENSITIVE: hephaestus/cli/utils.py  (`format_type == "json"`)
# format_system_info is case-INSENSITIVE: hephaestus/system/info.py (`.lower() == "json"`)
# Feeding the WRONG case to the case-sensitive one is a deliberate probe:
result = format_output(data, format_type="JSON")  # wrong case
assert "{" not in result   # MUST still fall back to text;
                           # fails if format_output is "helpfully" switched to .lower()
```

### Cheap manual non-vacuity spot-check (NOT committed)

```bash
# 1. Temporarily mutate the guard:
#    in hephaestus/cli/utils.py change  `== "json"`  ->  `.lower() == "json"`
# 2. Run only the probe test; confirm it now FAILS (RED):
pixi run pytest tests/unit/cli/test_utils.py -k "json_case" -q
# 3. Revert the mutation. Do NOT commit it.
```

### Layered-validation targeting (branch verified-local in operation)

A test can be non-vacuous and still guard nothing you mean it to guard. When
several layers reject the same invalid input, a boundary-level assertion is
true because an UPSTREAM validator refused the input, not because the guarded
selection guard works. Delete the guard and the suite stays green. The failure
mode is mis-targeting, not vacuity, so stronger assertions at the same boundary
do not fix it.

1. Remove the guarded condition (temporarily) and run the boundary test. If the
   test still passes, an upstream layer rejects the input first.
2. Re-target the test at the layer that owns the decision. Invoke the selection
   or classification function directly with the same fixture, and assert on its
   selection outcome (for example, an empty candidate list).
3. Remove the guard again. The re-targeted test must FAIL without the guard and
   PASS with it. Revert the removal. Do not commit it.

Do not keep the boundary-level test as the only guard for that condition. Keep
it for the upstream contract it actually pins, and give the guarded layer its
own test.

### Rule-selection discriminator (branch verified in operation)

When a plan or request carries a rule selector (`budget` against `fixed`, a
computed count against an override), the round trip proves wiring. It proves the
guard only when the two rules disagree on the fixture.

```python
# WEAK — both rules give 2 here, so the selector is unobservable.
assert count_by_budget(units, budget_seconds=0.05, max_parts=4) == 2
write_plan(units, fixed_count=2)

# STRONG — the budget rule gives 1, the override keeps 2.
assert count_by_budget(units, budget_seconds=240.0, max_parts=4) == 1
write_plan(units, fixed_count=2)
# Deleting the `rule == "budget"` guard around the minimality recheck now fails
# this test: the recheck compares the budget count (1) against the planned
# count (2) and raises.
```

Assert the guarded rule's value as a separate statement, not only as a comment.
The premise then fails at the fixture when a rule's arithmetic changes, and the
reviewer can see why the fixture discriminates.

### Helper-default selection (branch found by static review; not executed)

A shared test helper can resolve a missing argument from a default: a root, a
registry, or a context object. When the guarded branch or its root set depends
on that value, the default decides which side of the guard the fixture
exercises.

```python
# WEAK — the helper default resolves the live deployment root, while the
# fixture stages models under the test root. The guard's root sets stay equal,
# so the guard never runs and the test passes with the guard removed.
updated, authored, notes = _author(draft, runtime, refresh=(model,), ...)

# STRONG — pass the same root the production call site passes.
updated, authored, notes = _author(
    draft, runtime, refresh=(model,), admin_root=admin_root, models_root=selected_root,
)
```

The failure mode is mis-targeting, not vacuity: the assertions are correct, but
they pin the wrong case. When the default's own case is a supported case, keep
one test that passes the default explicitly and name that case in the
docstring. Do not let a coincidental default make the main guard's test cover
both cases.

Before trusting such a test, resolve the helper default against the production
call site. If the values differ, the branch is dormant. Pass the production
value explicitly, or keep a separate named test for the default's case.

### Sequential-guard fixture reachability (branch verified by source trace)

A function can have more than one early return in front of the branch named by
the test. A non-positive guard (`value <= 0`) before an age comparison consumes
a negative fixture before the age branch runs. If the store also declares the
range (`CHECK (value >= 0)`, a schema minimum, or an ingest clamp), the fixture
state cannot occur in operation.

```python
# WEAK — the non-positive guard returns first; the age branch never runs.
stale = {"epoch": -1.0}
assert fold([stale], now=1200) == []

# STRONG — a reachable stale value crosses the age boundary.
stale = {"epoch": 100.0}   # age 1100 > window 900
assert fold([stale], now=1200) == []

# Guard coverage stays in its own named test.
assert fold([{"epoch": 0.0}], now=1200) == []
```

Trace each fixture through the guards in order, and compare it with the
producer and storage constraints. When the fixture is outside the declared
range, the test covers a state that the store cannot hold. Keep the guard's own
test separate, so a later change to either branch fails a named test.

### Residual risks the reviewer should still watch

- The mutation table is a **reasoning aid, not executed proof.** The plan has not
  RUN the tests or applied the mutations; the non-vacuity claims are argued, not
  demonstrated, until implementation runs them (ideally with the optional
  spot-check).
- `assert "{" not in result` assumes the TEXT rendering of the chosen dict never
  contains a literal `{`. It is safe for `{"name": "hephaestus", "version":
  "0.3.0"}` (plain-string values), but the assertion is **data-dependent** — a
  dict whose VALUE contained `{` would break the discriminator. Choose test data
  so the negative assertion is sound.
- The case-sensitivity asymmetry (`format_output` `== "json"` vs
  `format_system_info` `.lower() == "json"`) was reviewer-verified in this
  session, but **line numbers drift.** Implementation MUST re-confirm the guard
  is still `== "json"` (case-sensitive) before relying on the `"JSON"` probe.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| ProjectHephaestus | Issue #1509 re-plan (NOGO → revised) — document the silent `format_type` fallback in `format_output`/`format_system_info` | Planning-only; not executed. Distinct from PR #2853 (which captured the separate "Arm B: document the fallback" learning in `error-message-consistency-optional-dependency-pola` v2.1.0). |
| Internal CI test-plan runner | Post-merge review finding: a fixed-count round trip did not prove the rule-selection bypass, fixed by a test-only follow-up PR | Executed: with the rule-selection guard removed, the corrected test fails at that guard's error; the guard was restored. The changed test file passed locally; every CI shard passed. |
| Static review of a cross-root refresh guard | A new strict-store-selection test omitted the helper's admin-root argument while the guard depended on which registered store each pin named | Not executed: static review traced the helper default to a live root while the fixture staged models under the test root, so both root sets stayed equal and the guard never ran. The fix passed the production roots explicitly and named the default's case in a separate docstring. |
| Internal implementation review | Review thread on a stale-value test for a time-bounded alert lane | Verified by source trace: the `-1.0` fixture hit the non-positive guard, and the `100.0` fixture at `now=1200` hit the window-exit branch. The focused suite passed (71 tests). The stored-value path did not run against a live database. |
