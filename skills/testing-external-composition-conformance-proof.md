---
name: testing-external-composition-conformance-proof
license: BSD-3-Clause
description: "Review or build a test-only conformance proof that an external composition matches a production reference path. Use when: (1) a driver runs serialized requests through a panel or stage with fake ports, (2) the expected transcript or oracle lives in the test fixture, (3) a static import guard must prove the fixture cannot reach forbidden internals, or (4) a test compares canonical identity, slot order, or result shape."
category: testing
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [conformance, oracle, reference-path, import-guard, fail-closed, vacuous-test, pr-review]
---

# External Composition Conformance Proof

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-30 |
| **Objective** | Make a conformance or parity test prove that an external composition matches the production reference path. |
| **Outcome** | Operational review rule. A test-local reference copy gives a false proof. Use a production-derived oracle, a committed fixture from the reference path, or a recorded premise failure. |

## When to Use

- A test-only driver runs serialized requests through a panel or stage and claims parity with a production reference path.
- The expected transcript, canonical output, or oracle is built in the test fixture.
- A static import guard must prove that the fixture cannot reach forbidden coordinator or transport internals.
- A test compares canonical identity, slot order, body, or serialized result shape between two paths.
- You review a green conformance test and must decide whether it can fail.

## Verified Workflow

### Quick Reference

```python
# CIRCULAR: the "reference" repeats the driver loop.
expected = local_reference_transcript(...)   # same panel and same fake executor
assert driver.transcript() == expected       # true by construction

# FALLBACK when the production reference imports forbidden internals:
# read a committed canonical fixture from the reference module, byte-for-byte.
# If no fixture exists, record the premise failure. Do not author a local reference.

# PROBE: change one reference rule. The comparison test must fail.
```

### Suggested Approach

1. Trace each side to its source. The implementation side comes from the driver. The expected side must come from the production reference module, or from a committed fixture that the reference module owns. A function in the test fixture that repeats the driver loop or builds the same object from the same inputs is a copy, not a reference.
2. Find values that are equal by construction. Slot order from one policy, body text from one fake executor, and a result-shape literal in both transcripts cannot detect divergence. Report these assertions as vacuous.
3. Prefer the production reference when its transitive import closure is clean. Invoke the reference path in the test with fake ports only after the import guard proves that the closure has no forbidden module.
4. Use a committed canonical fixture when the reference path imports forbidden internals. Read the fixture byte-for-byte from the merged reference module. If the reference path exposes no fixture, record the premise failure. Do not hand-author an expected transcript.
5. Compare production rules, not only field names. Check the round or request identity format and the aggregate verdict parser. A fixture that hardcodes a verdict from the input kind can pass while the production path parses the aggregate body.
6. Derive compared values from real objects. Read serialized keys from the actual result object. Do not put one constant tuple in both transcripts and compare the two copies.
7. Make the import guard fail closed. An unresolved import of a project module must stop the guard. Scan the full transitive closure and the package initializers. Detect dynamic import forms, including `__import__`, `import_module`, and `getattr` on a module with a string literal.
8. Prove that the oracle can fail. Temporarily change one reference rule, such as the identity format or the verdict parser. Run the comparison test. It must fail. Revert the change. A test that stays green has a circular oracle.
9. Cover the last failure boundary. A failure in the final participant must stop aggregation. A failed run must return a failed result with no approval field.
10. Set the review verdict. A test-local reference copy is a blocking finding. State that the test passes by construction and cannot detect divergence from the production reference path.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Test-local reference copy | Added a reference function in the fixture that repeated the driver loop with the same panel and fake executor. | The compared values were equal by construction. The test could not fail when production diverged. | Derive the expected side from the production reference path or a committed fixture. A copy is not an oracle. |
| In-test call without a closure check | Called the production reference path to build the expected transcript. | The reference path imported coordinator-adjacent internals. The call broke the isolation claim of the fixture. | Check the transitive closure first. When it has a forbidden module, use the committed fixture fallback or record a premise failure. |
| Hand-authored transcript | Authored a reference transcript after the plan required a production-derived one. | The plan forbade a hand-authored value. The authored copy masked the missing production fixture. | A missing reference fixture is a premise failure. Do not invent a substitute. |
| Shared literal for result shape | Returned one hardcoded tuple from both transcripts and compared the two tuples. | The assertion compared a constant to itself. | Read the keys from the real serialized object. |
| Hardcoded canonical verdict | Set the verdict from the source kind and ignored the aggregate body. | The driver could pass with any aggregate text. It did not prove the canonical rule. | Use the production aggregate parser and identity rules. |
| Fail-open import guard | Skipped project modules that did not resolve to a file. | A future or renamed forbidden module would not stop the guard. | Fail closed on an unresolved project import. Scan dynamic forms and package initializers. |

## Results & Parameters

### Configuration

```yaml
oracle_provenance:
  production_reference_closure_clean: invoke_in_test
  production_reference_imports_forbidden: committed_fixture_from_reference_module
  no_reference_fixture: record_premise_failure
  test_local_reference_copy: reject
comparison_fields:
  - serialized_result_keys_from_real_object
  - canonical_identity_from_reference_rules
  - aggregate_verdict_from_parser
import_guard:
  unresolved_project_import: fail_closed
  dynamic_import_forms:
    - __import__
    - import_module
    - "getattr(module, literal)"
  scan_scope:
    - fixture
    - helpers
    - transitive_closure
    - package_initializers
mutation_probe:
  change: one_reference_rule
  expected: comparison_test_fails
  unchanged_result: circular_oracle
```

### Expected Output

- Each expected value traces to the production reference path or a committed fixture that the reference module owns.
- The import guard stops on unresolved imports and on dynamic import forms.
- A small change to a reference rule makes the comparison test fail.
- A failed run returns a failed result and no approval.
- The review states a blocking finding when the reference is a copy.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Internal test-suite review | Read-only review of a test-only conformance pull request for an external review-panel composition. | [notes.md](./testing-external-composition-conformance-proof.notes.md) |

## References

- [Non-Vacuous Regression Guards](testing-non-vacuous-regression-guards-behavior-unchanged.md)
- [PR Review Evidence Discipline](agents-pr-review-evidence-discipline.md)
- [Before/After Comparison Baseline Validation](before-after-comparison-baseline-validation.md)
