---
name: testing-multi-rule-validation-rejection-matrix
license: BSD-3-Clause
description: "Test a multi-rule input-shape validator with one negative fixture per rejected constraint, and assert that the rejection states the complete expected form without echoing the value. Use when an acceptance criterion names rejection classes such as wrong prefix, wrong length, and disallowed character, when the message must name the requirement the value did not meet, when one negative test uses an all-invalid sentinel, or when several entry points accept the same value."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: unverified
tags:
  - testing
  - validation
  - rejection-classes
  - negative-test
  - fixture-matrix
  - mutation-check
  - error-message
  - input-shape
  - entry-point-matrix
---

# Multi-Rule Validation: One Rejection Fixture per Rule

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Cover each constraint of a multi-rule input validator with a dedicated negative fixture, and assert that the rejection names the complete expected form without echoing the value. |
| **Outcome** | Operational. Derived from a base-state code and test read during issue planning; no mutation run was executed for this entry. |

A validation rule with several independent constraints (fixed prefix, exact length, allowed
character class) needs one negative fixture per constraint. A fixture that violates every
constraint at once proves only that the combined check rejects the value. It stays green when
one constraint is deleted.

## When to Use

- An acceptance criterion names rejection classes, such as wrong prefix, wrong length, and a
  disallowed character.
- An acceptance criterion requires the rejection message to name the requirement the value did
  not meet, or to state the expected form without echoing the value.
- One validator enforces several independent constraints on an accepted value.
- An existing negative test supplies one clearly invalid sentinel value.
- A producer validates a value before storage, and a consumer applies the same rule independently.
- Several entry points accept the same value, for example an interactive prompt and a
  non-interactive call.

## Verified Workflow

### Quick Reference

Use one fixture per constraint. Each fixture violates exactly one constraint and satisfies the
others. Example rule: a fixed `key_` prefix followed by exactly 8 alphanumeric characters.

| Rejection class | Fixture shape | Constraints satisfied |
| --- | --- | --- |
| wrong prefix | 3 wrong characters + 8 valid alphanumerics | length, character class |
| too short | valid prefix + 7 alphanumerics | prefix, character class |
| too long | valid prefix + 9 alphanumerics | prefix, character class |
| disallowed character | valid prefix + 7 alphanumerics + 1 symbol | prefix, length |

The prefix and lengths are illustrative. Use the constraints that the code enforces.

### Suggested Approach

1. **List every constraint from the validator that owns the decision.** Read the shared shape
   check and the consumer-side check. Confirm that they enforce the same constraint set (prefix,
   length, character class), and record the file and symbol of each. Do not infer the rule from
   an error message or from the issue text.
2. **Build one fixture per constraint.** Each fixture must violate exactly one constraint and
   satisfy all others, as in the Quick Reference table. Name the mutation that each fixture
   catches: delete that constraint and confirm the fixture's test turns red. A test that stays
   green under the deletion guards nothing.
3. **Treat an all-invalid sentinel as a smoke case only.** A value that fails every constraint
   can stay as one combined rejection example. It does not satisfy a per-class coverage
   criterion.
4. **Assert the message names the complete expected form.** A message that names only the prefix
   is also shown for a wrong-length or disallowed-character value that already has the correct
   prefix. The operator reads a rule that the value met. Assert that the message states the
   complete form: prefix, exact length, and allowed character class. When a requirement asks for
   the specific unmet requirement, assert the per-class wording. Assert also that the submitted
   value does not occur in output, error text, or logs.
5. **Validate before any storage mutation.** For each rejected fixture, assert that the prior
   stored value is unchanged or that the credential file is absent. A validator that runs after
   a replacement destroys a valid stored value with an invalid one.
6. **Run the class matrix through every accepting entry point.** For each entry point
   (interactive prompt, non-interactive call, configuration or environment loader), supply the
   same fixtures and assert the same rejection. When the entry points share one choke point,
   still test each path's argument and error behavior, because an untested path can call a
   different function.
7. **Cover the consumer-side check independently.** The producer check and the consumer check
   are defense in depth. Keep a behavioral test that the consumer rejects a shape-bad value
   without the producer, and assert that the consumer error does not echo the value.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| One all-invalid sentinel | Tested rejection with a single value that failed prefix, length, and character class together. | Removing the length check or the character-class check left the test green. | Use one fixture per constraint, and each fixture violates only that constraint. |
| Prefix-only message accepted | Asserted only that the rejection message contained the prefix phrase. | A wrong-length or disallowed-character value produced the same message, which named a rule that the value met. | Assert the complete expected form and, when required, the per-class wording. |
| Tested only the interactive path | Ran the rejection test through one prompt entry point only. | A second, non-interactive entry point was a separate call site and could bypass the matrix. | Run the same class matrix through every accepting entry point. |
| Validation after the storage write | Rejected an invalid value only after the storage replacement was prepared or applied. | An invalid value can replace a working stored value before it is refused. | Validate first, then publish, and assert that rejected input leaves prior state unchanged. |
| Validator read from the message text | Derived the accepted rule from the existing error string. | The string named only the prefix, not the full constraint set. | Read the validator and the consumer check that own the decision. |

## Results & Parameters

### Configuration

```yaml
validation_fixture_matrix:
  rule: "<fixed prefix> + <exact length> + <allowed character class>"
  fixtures:
    wrong_prefix: "satisfies length and character class"
    too_short: "satisfies prefix and character class"
    too_long: "satisfies prefix and character class"
    disallowed_character: "satisfies prefix and length"
  assertions_per_fixture:
    - rejected_before_storage_mutation
    - message_names_complete_expected_form
    - value_absent_from_output_and_logs
    - prior_state_unchanged
  entry_points: [interactive, non_interactive, loader]
  consumer_independence: "separate behavioral test rejects a bad value without the producer"
```

### Expected Output

- Each fixture fails only when its own constraint is missing.
- The removal of any one constraint turns the matching test case red.
- Every accepting entry point rejects all rejection classes.
- Each rejection message states the complete expected form and does not echo the submitted value.
- A rejected value leaves the prior stored value or absent file unchanged.
- The consumer-side check rejects a shape-bad value with no producer call.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| A repository with a validated input-acceptance flow (generalized) | Issue-plan authoring at a pinned base commit | The base code read showed one shared shape check and one all-invalid sentinel test; the residual plan added the per-class fixture matrix, complete-form message assertions, and an every-entry-point check. No mutation run was executed, so this entry is locally reasoned and not CI-verified. See [notes](testing-multi-rule-validation-rejection-matrix.notes.md). |

## References

- [parse-boundary-error-context-safe-access](parse-boundary-error-context-safe-access.md) — test each parser rejection branch with one distinct missing field.
- [testing-non-vacuous-regression-guards-behavior-unchanged](testing-non-vacuous-regression-guards-behavior-unchanged.md) — discriminating fixtures and mutation checks for guards.
- [cli-probe-parameter-validation-precedence](cli-probe-parameter-validation-precedence.md) — keep one invalid value when probing a CLI command body.
