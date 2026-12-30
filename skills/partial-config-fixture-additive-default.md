---
name: partial-config-fixture-additive-default
description: "Isolate a test that overrides selected fields of a shared configuration fixture when another inherited field adds to the asserted aggregate. Use when a capacity, budget, quota, or warning test fails because the actual total includes an unrelated default from the shared fixture."
category: testing
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - testing
  - fixture-isolation
  - partial-override
  - additive-default
  - shared-profile
  - capacity
  - aggregate-assertion
---

# Partial Config Fixture Override Leaves Additive Defaults Active

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Keep a test that overrides selected fields of a shared configuration fixture isolated from unrelated additive defaults. |
| **Outcome** | Root cause identified by local test output and source inspection; the source task reported the failure and did not apply a test repair. |

A test can copy a shared configuration object and override one field to isolate
one calculation. Other fields in the copy remain active. If the calculation
adds several contributors, an unchanged contributor can change the result even
when the overridden field is correct. A new cap limits one contributor. It does
not neutralize a separate additive contributor.

## When to Use

- A behavior test copies a shared profile, policy, or context and updates only
  the fields related to a new limit or feature.
- The test changes a cap, ceiling, quota, warning, or budget calculation and
  expects a total that names only the parts the test set.
- The actual aggregate is larger or smaller than expected, and its full
  diagnostic lists a contributor that the test did not set.
- A new configuration field changes the total while the shared fixture keeps
  older fields with nonzero values.
- A passing or failing test depends on a shipped profile default even though its
  name says that it tests one local rule.

## Verified Workflow

### Quick Reference

List every contributor to the asserted aggregate. Set each contributor outside
the test intent to a neutral value in the fixture copy, or assert it explicitly
when the test covers its default.

```python
profile = shared_profile.model_copy(
    update={
        "target_limit": 1,  # Field under test.
        "unrelated_additive_baseline": 0,  # Neutralize the inherited contributor.
    }
)
```

```text
total = fixed_parts + max(capped_surplus, independent_baseline)
```

A cap on `capped_surplus` does not bound `independent_baseline`.

### Suggested Approach

1. Read the production calculation that produces the value or diagnostic. List
   each input that adds to the result, takes a maximum or minimum, or replaces a
   default.
2. Compare that list with the shared fixture. Mark each input as controlled by
   the test, inherited from the fixture, or derived from another input.
3. Decide the intent of the test:
   - To isolate one rule, set every inherited contributor outside the test
     intent to a neutral value such as `0`, an empty collection, or an explicit
     `None` that disables the term.
   - To test default inheritance, keep the default and assert its value and its
     contribution to the total.
4. Update the expected value from the controlled inputs. Do not copy the
   observed total into the assertion without explaining each term. That hides
   whether the new rule or an unrelated default caused the result.
5. Read the full failure diagnostic before you change production code. A
   diagnostic that lists each contributor shows which term the test omitted.
   Confirm that the production aggregation matches its contract before you
   classify the failure as a test-isolation defect.
6. When you add a new cap, budget, or policy field, inspect existing tests that
   partially override the same shared fixture. Their expected totals can become
   stale when the new field joins an aggregate that already has an additive
   default.
7. Re-run only the affected behavior test under the repository test procedure.
   Confirm that it fails for the intended rule when that rule is broken, not
   because of an unrelated fixture default.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | --------------- |
| 1 | A behavior test overrode the new per-target limit in a shared profile copy and expected a total from the fixed parts only. | The copy kept an independent additive baseline from the shared profile. The calculation took the larger of the capped surplus and that baseline, then added the fixed parts, so the actual total was larger than the expected text. | A cap does not neutralize an orthogonal additive contributor. Set every contributor outside the test intent to a neutral value. |
| 2 | Compare only the short expected phrase with the actual diagnostic. | The expected phrase named the intended parts, while the actual diagnostic listed every contributor. The comparison did not show which inherited term caused the excess. | Read the full breakdown and map each term to the fixture before you change code or the assertion. |

## Results & Parameters

### Configuration

```yaml
fixture_rule:
  identify_additive_terms: [fixed_part, capped_term, independent_baseline]
  isolate_rule: set_inherited_terms_to_neutral
  test_default_rule: keep_default_and_assert_its_contribution
  update_on_new_cap: audit_partial_override_tests_for_same_aggregate
  diagnostic_check: map_every_actual_term_to_fixture_input
```

### Expected Output

- The test controls each input that adds to the asserted total.
- An inherited default contributes only when the test explicitly covers its
  default behavior.
- The failure message names the intended contributor when the tested rule
  breaks.
- New cap or budget fields do not leave old aggregate tests bound to unrelated
  shared defaults.

## Verified On

| Project | Context | Details |
| -------- | ------- | ------- |
| Python control-plane test suite | Focused pytest run and source inspection | One aggregate-warning assertion failed because its shared profile copy kept a nonzero additive baseline. See [notes](partial-config-fixture-additive-default.notes.md). |

## References

- [testing-stale-assertions-after-config-channel-migration](testing-stale-assertions-after-config-channel-migration.md): when a refactor moves a setting to a new configuration channel.
- [fix-default-value-test-mismatch](fix-default-value-test-mismatch.md): when a source default changes without a matching test update.
- [autoscaler-hold-trace-effective-ceiling-layers](autoscaler-hold-trace-effective-ceiling-layers.md): how multiple configuration layers bound an operational capacity value.
