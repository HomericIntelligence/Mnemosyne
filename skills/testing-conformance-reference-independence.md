---
name: testing-conformance-reference-independence
description: "Verify that a conformance or equivalence test compares a driver against an independent production reference and is not true by construction. Use when a test claims a production-backed reference path, when a reference helper lives in the test tree, when both test paths share the code that computes a compared value, when one source-kind branch still copies the driver, or when a review asks whether a differential test is tautological."
category: testing
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - conformance-test
  - differential-test
  - production-reference
  - oracle-independence
  - tautology
  - mutation-probe
  - spy-call-count
  - test-review
---

# Conformance Test Reference Independence

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Decide whether a conformance test compares an external driver with a production-backed reference, or passes because both sides run the same code. |
| **Outcome** | Successful. The production entry point ran during the reference path, a driver-only mutation made the comparison fail, and one remaining hand-written branch was reported as a non-blocking limit. |

## When to Use

- A test claims to compare a driver, composition, or implementation with a "reference path" or "production reference".
- A test tree defines a reference transcript, a golden builder, or a second driver.
- A review asks whether an equivalence or conformance test is tautological, true by construction, or missing an independent oracle.
- A reference handles more than one source kind or mode, and one branch may call production helpers while another branch repeats driver code.
- The driver receives production functions by injection, and you must decide whether the compared value has an independent owner.

## Verified Workflow

### Quick Reference

```text
Trust a conformance comparison only if:
1. each reference branch calls a production entry point (count calls with a spy);
2. a mutation in a driver-only seam makes the comparison fail;
3. no compared field is computed by the same helper on both sides.
```

### Suggested Approach

1. List each input kind or mode of the reference path. Do not treat "the reference" as one uniform path. A reference can call a production helper for one branch and build the result with test-written statements for another branch. Judge each branch separately.

2. Spy on the production entry point during a reference run. Count the calls. The expected count is one call for each participant slot plus one call for the aggregate step, or the equivalent count for the decision under test. A count of zero shows a copy, not a production reference.

3. Change one seam that only the driver uses, such as the identity factory, the source snapshot, or the verdict parser. Run the comparison. The comparison must fail. If it still passes, the compared value is shared, hardcoded, or derived from the driver.

4. Find the owner of each compared field. A shared public controller, a fake port, or a deterministic fixture is acceptable. A shared helper that computes the same compared value on both sides makes that field true by construction. When both sides call the same production helper, a literal assertion that pins the production format can add protection against a change in that helper.

5. Do not extend a weak branch into a broad GO claim. Report which cases are production-backed and which cases compare two test-written paths. When the requirement permits later extension, record the limit as a non-blocking finding.

6. Confirm that the test is genuine and offline at the reviewed commit. Run it from an isolated worktree at the exact head. Check that the production source diff is empty. Use fake ports and a fake clock. Confirm that the external driver import closure includes no transport or network module.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Trust the file name "reference" | Accepted the reference as production-backed because it imported the production controller | One source-kind branch still built the result object with the same statements as the driver. The comparison for that branch passed by construction | Inspect every branch of the reference and check which production helper builds the compared value |
| Mutate an internal production helper after an outer validation | Patched a production helper to append text to its input after the caller had already parsed the original text | The caller accepted the original text and the helper rejected the changed text, so the controller never completed and the test loop did not terminate | Change a seam owned by the driver, or change the input before the production call. Do not place a mutation between two validations of the same value |
| Compare a literal shape tuple on both sides | Both transcripts returned the same literal tuple for the serialized result shape | The assertion compared a constant with itself and could not fail when the serialized contract changed | Derive the shape from the serialized type on each side |

## Results & Parameters

### Configuration

```yaml
reference_check:
  production_spy:
    target: production_entry_point
    expected_calls: reviewers + aggregator
  driver_mutation:
    change: injected_identity_factory
    expected: comparison_fails
  branch_audit:
    list: each_source_kind_or_mode
    owner: production_helper_or_test_written_path
isolation:
  checkout: reviewed_commit
  production_diff: empty
  ports: fake
```

### Expected Output

- The production spy count matches the expected number of calls for every production-backed branch.
- The driver-only mutation makes the transcript comparison fail.
- Each branch has a named owner for the compared fields.
- The test passes at the exact reviewed head without network access or a live token.
- The review report names any branch that is compare-only.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Isolated Python project | Test-only conformance proof with two input modes | Ran the production call-count spy, the driver-only identity mutation, the source-diff check, and the offline test suite. |

## References

- [Non-vacuous regression guards](testing-non-vacuous-regression-guards-behavior-unchanged.md)
- [Probe mutation restore verification](probe-mutation-restore-verification.md)
- [Model-checking gate vacuity](testing-model-check-gate-vacuity.md)
- [Library/product import boundary enforcement test](library-product-import-boundary-enforcement-test.md)
