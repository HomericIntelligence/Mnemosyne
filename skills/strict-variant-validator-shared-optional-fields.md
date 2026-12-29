---
name: strict-variant-validator-shared-optional-fields
license: BSD-3-Clause
description: "Keep a strict validator for one schema variant aligned with the optional fields of the shared base shape, and read the cause chain before diagnosis. Use when a derived event or document variant rejects an optional base field, when a late-stage or hard-limit path fails with an unknown-field error that a caller reports as an unrelated invariant error, or when a new variant validator copies an exact allowed-key set."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - schema-validation
  - strict-validator
  - allowed-key-set
  - optional-field
  - event-variant
  - sibling-parity
  - error-misattribution
  - exception-cause
  - fail-closed
---

# Strict Variant Validators Must Accept Shared Optional Fields

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Stop a strict validator for one schema variant from rejecting valid input that carries an optional field of the shared base shape. |
| **Outcome** | Operational. A derived event variant rejected an optional string field that a sibling variant accepted. A late-stage recovery path failed, and a caller re-wrapped the rejection into an unrelated invariant error. The fix mirrors the sibling conditional field and adds tests for the accepted field and for an unknown field. |

A schema family has one base shape and more than one variant event. A strict validator for each
variant can check an exact set of allowed keys. An optional field of the base shape can be
accepted by one sibling variant and omitted from the allowed set of another variant. A caller can
then catch the validation error and raise a different error that names a reducer or invariant.

## When to Use

- A strict validator for one variant of a shared event or document shape checks an exact
  allowed-key set, and a sibling variant accepts an optional field of the base shape.
- A valid request fails at a late stage or at the hard-limit path with an unknown-field error.
- A caller catches the validation error and raises an error that names a reducer, derivation, or
  invariant. The outer error points to the wrong layer.
- You add a variant validator that copies an exact allowed-key set from a sibling and feeds the
  same reducer or normalizer.
- The interface document says that the variant has the fields of the base event, but the
  validator list of allowed fields is shorter.

## Verified Workflow

### Quick Reference

```text
1. READ THE CAUSE CHAIN FIRST. The outer error can name a reducer or invariant
   while the inner validation error names the unknown field.
2. DIFF THE ALLOWED SETS. Compare the variant allowed-key set with the shared
   base shape, the interface document, and each sibling validator.
3. MIRROR THE OPTIONAL FIELD. Add the optional field to the variant allowed set
   only when the input contains it, as the sibling validator does. Keep the
   value in the normalized event.
4. TEST BOTH BRANCHES. One case carries the optional field and must pass. One
   case carries an unknown field and must fail.
```

### Suggested Approach

1. **Read the cause chain before you change the reducer.** A wrapper that catches the validation
   error and raises a new error can hide the real defect. Inspect the cause chain (`__cause__`)
   before you change the reducer, the derivation, or the invariant check.
2. **Diff every variant allowed set with the base shape.** The shared interface document, the
   base event definition, and each sibling validator give the expected field set. Find the field
   that one variant accepts and another variant omits.
3. **Mirror the sibling conditional field.** Add the optional field to the variant allowed set
   the same way as the sibling validator: accept it when the input has it, and keep the
   validator strict for unknown fields.
4. **Keep the normalized value.** Pass the optional field into the shared reducer. A validator
   that accepts the field and drops the value loses evidence.
5. **Test acceptance and rejection together.** Add one case that carries the optional field at
   the late or hard-limit stage. Add one case with an unknown field that must fail. Run the
   mutation check: remove the fix and confirm that the new case fails.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Variant copied a sibling exact allowed-key set without the optional fields | Added a new event variant with a strict field list that omitted the optional base field | A valid input that carried the optional field failed with an unknown-field error. A caller re-wrapped the error as an unrelated invariant error | Compare each variant allowed set with the base shape and the sibling validators. Mirror conditional optional fields and test the case that carries the field |
| Treated the re-wrapped error as the root cause | Inspected the reducer and the invariant named by the outer error | The reducer was correct. The validation error in the cause chain named the unknown field | Read the cause chain first, before you inspect the named invariant |

## Results & Parameters

### Allowed-set comparison

```text
expected_allowed = base_fields | variant_fields | sibling_optional_fields
assert variant_allowed_set == expected_allowed
```

### Expected Output

- A request with the optional field is accepted by the variant validator and by the shared
  reducer.
- A request with an unknown field fails with an error that names the field.
- The caller error keeps the validation error in the cause chain.

## Verified On

| Project | Context | Details |
| --------- | ---------------- | --------------- |
| A pipeline repository with a versioned event schema | Review remediation of a strict event-variant validator | The variant rejected an optional field that its sibling validator accepted. A late-stage path failed with a re-wrapped error. The fix mirrored the sibling conditional field and added tests for the with-field, without-field, and unknown-field cases. See [notes](strict-variant-validator-shared-optional-fields.notes.md). |

## References

- [credential-change-older-strict-readers](credential-change-older-strict-readers.md) — a
  strict reader across a release boundary rejects a new field.
- [pydantic-discriminator-multi-variant-state](pydantic-discriminator-multi-variant-state.md) —
  multi-variant schema validation with a discriminator.
- [parse-failure-attribution-across-pipeline-layers](parse-failure-attribution-across-pipeline-layers.md) —
  attribute a failure to the layer that produced the bad value.
- [planning-mirror-sibling-pattern-thread-all-consumers](planning-mirror-sibling-pattern-thread-all-consumers.md) —
  thread a new identifier through all sibling consumers in the same change.
