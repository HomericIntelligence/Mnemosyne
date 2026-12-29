---
name: ty-exact-type-guard-redundant-cast
description: "Remove a redundant typing.cast after an exact-type guard when ruff reports TC006 and the type checker reports redundant-cast. Use when both diagnostics point at the same cast that follows a type(value) is ExactType test."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - ty
  - type-checker
  - typing-cast
  - narrowing
  - ruff
  - TC006
  - redundant-cast
  - python
---

# Remove a Redundant Cast After an Exact-Type Guard

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Clear both `ruff` TC006 and a type-checker `redundant-cast` warning on one `typing.cast` without suppression. |
| **Outcome** | Successful. Deleting the cast fixed both findings because the type checker narrows the value after a `type(value) is ExactType` guard. Quoting the cast type expression fixes TC006 only and keeps the redundant-cast warning. |
| **Verification** | verified-local: the linter, the type checker, and the focused tests passed after the edit. |

## When to Use

- A runtime guard tests one exact type, for example `if type(value) is not ExactType: return ...`, and a later line wraps the value in `cast(ExactType, value)`.
- `ruff check` reports TC006 (`runtime-cast-value`) on the cast type argument.
- The type checker reports `redundant-cast` on the same value because the guard already narrows it.
- You must satisfy both tools with one minimal edit. Do not add `noqa` or ignore comments.

## Verified Workflow

### Quick Reference

```python
# Before: ruff TC006 and type-checker redundant-cast on the same cast
if type(value) is not ExactType:
    return refusal()
narrowed = cast(ExactType, value)

# After: delete the cast; the exact-type guard already narrows the value
if type(value) is not ExactType:
    return refusal()
narrowed = value
```

```bash
ruff check path/to/module.py
ty check path/to/module.py
```

### Suggested Approach

1. Read both diagnostics and confirm that they name the same expression.
2. Choose the repair from the finding pair:

| Findings | Checker narrows after the guard | Action |
| ------- | ------------------------------- | ------ |
| TC006 only | No | Keep the cast and quote the type expression: `cast("ExactType", value)`. |
| TC006 and `redundant-cast` | Yes (`type(value) is ExactType` or `is not ExactType`) | Delete the cast and use the value directly. |

3. Remove `cast` from the `typing` import when the module has no other use.
4. Re-run the linter and the type checker on the changed file. If `redundant-cast` remains, the checker did not narrow the guarded expression. Restore the quoted cast or fix the narrowing condition.
5. Confirm that the change has no runtime effect: `typing.cast` returns its argument unchanged.

Related guidance:

- [mypy-narrow-cast-not-assert-ruff-s101](mypy-narrow-cast-not-assert-ruff-s101.md) covers a cast that is necessary to narrow a sentinel union under mypy.
- [ty-classmethod-isinstance-cls-no-narrow](ty-classmethod-isinstance-cls-no-narrow.md) covers a guard that does not narrow (`isinstance(value, cls)` in a classmethod).
- [ruff-specific-rule-fixes](ruff-specific-rule-fixes.md) covers other Ruff rule repairs.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | -------------- |
| 1 | Quote the cast type expression (`cast("ExactType", value)`) to clear TC006 | TC006 cleared, but the `redundant-cast` warning stayed because the exact-type guard already narrows the value | When both findings hit the same cast after an exact-type guard, delete the cast instead of quoting it |
| 2 | Keep the cast and suppress one diagnostic with `noqa` or an ignore comment | The suppression hides a signal: the cast has no effect after the guard and leaves an unused construct | Fix the code; do not suppress either diagnostic |

## Results & Parameters

- Diagnostic pair: `ruff` TC006 on the cast type argument and `redundant-cast` from the type checker on the same expression.
- Fix: replace `cast(ExactType, value)` with `value` and delete the unused `cast` import. No runtime behavior changes.
- Applies to: `type(value) is ExactType` and `type(value) is not ExactType` guards before the cast.
- Does not apply to: values that the checker cannot narrow (keep the quoted cast) or guards that do not narrow (see related entries).
- Scope note: observed with one `ty` release; a later release may narrow more patterns. Re-run the type checker after the edit.
- Supporting evidence: [ty-exact-type-guard-redundant-cast.notes.md](ty-exact-type-guard-redundant-cast.notes.md)
