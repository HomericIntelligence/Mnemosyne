---
name: closed-strenum-state-field-migration
description: "Replace a free-form string state field with a closed per-stage StrEnum whose member values equal the legacy strings. Use when: (1) a state field holds raw strings and you need runtime validation without a sweep of every comparison site; (2) a durable journal or label text must stay byte-stable across the change; (3) several stages share state names such as ENTER, so a membership check cannot prove the owning stage."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [python, enum, strenum, state-machine, runtime-validation, migration, byte-stable, durable-journal, enum-registry]
---

# Closed StrEnum State Field Migration

**Supporting detail:** [notes](./closed-strenum-state-field-migration.notes.md)

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-29 |
| **Objective** | Add runtime validation to a free-form string state field without a sweep of every comparison site and without a durable-format change. |
| **Outcome** | One `StrEnum` for each stage, with member values equal to the legacy strings. Every equality test, format string, and serialized record keeps the same result and the same bytes. Only the write sites get a new call. |

A state field typed `str` accepts any text. A member of a `StrEnum` compares equal to its value, formats as its value, and serializes as its value. These properties give a closed vocabulary at runtime while the serialized state text stays the same.

## When to Use

- A state field is typed `str`, and the valid states are string literals.
- An acceptance criterion says "reject a raw state string" or "reject a cross-stage state".
- A durable journal, label, or checkpoint writes the state text, and an older binary must read the same text after a rollback.
- Several stages declare the same state names, such as `ENTER` or `EVAL`. A name-only membership check cannot prove that the owning stage declares the state.

## Verified Workflow

### Quick Reference

```python
from enum import StrEnum

# The member value equals the legacy literal. Equality, formatting, and JSON
# serialization stay byte-stable.
class PlanningState(StrEnum):
    ENTER = "ENTER"
    PLAN_WAIT = "PLAN_WAIT"

assert PlanningState.PLAN_WAIT == "PLAN_WAIT"
assert f"{PlanningState.PLAN_WAIT}" == "PLAN_WAIT"

# A registry of enum CLASSES: collect distinct classes with dict.fromkeys.
# type(cls) is the metaclass EnumType, not the class.
STATE_ENUMS: dict[StageName, type[PipelineStateEnum]] = {
    StageName.PLANNING: PlanningState,
}
ENUM_TYPES = tuple(dict.fromkeys(STATE_ENUMS.values()))
MEMBERS = tuple(m for enum in ENUM_TYPES for m in enum.__members__.values())
```

### Suggested Approach

1. Define one `StrEnum` for each stage. Set each member value to the legacy literal. The comparison, format, and serialization properties then make every existing comparison site and every durable record correct with no edit.
2. Declare the closed union of the stage enums as a type alias. Map each stage to its enum. Build a reverse map from state name to owner stage for diagnostics only.
3. Validate the pair, not the member name alone. A name such as `ENTER` can exist in several enums. A validation function must take the stage and the state, resolve the member with `Enum[name]`, and reject a member that the stage enum does not own.
4. Put the transition in one method on the item. Validate the destination, append the history event, then set `stage`, `state`, and `updated_at`. A failed validation or a failed append must leave every field unchanged. Make the same-stage and cross-stage entry points thin wrappers of that one method.
5. Resolve the initial state at construction. Declare the field as `State | None = None`. In `__post_init__`, resolve `None` to the entry member of the stage, and validate a supplied value against the stage. This removes each empty-state branch and each raw `"ENTER"` seed.
6. Change only the write sites. A comparison site needs no edit. Each direct `item.state = X` becomes the transition call.
7. Prove the bytes. Add one test that the exported record written from a legacy string equals the record written from the enum member.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Collect enum classes with `{type(e) for e in mapping.values()}` | Used `type()` to get the class of each enum in a registry. | `type()` of a class is its metaclass. The set held one `EnumType`, not the enum classes. A later `isinstance` test and a later iteration failed. | Use `dict.fromkeys(mapping.values())` to collect distinct class objects. |
| Iterate the collected "enum class" set | Wrote `for member in enum` over the set above. | The single element was `EnumType`. A class whose metaclass is `type` is not iterable. Python raises `TypeError: 'type' object is not iterable`. | Iterate the enum class with `enum.__members__.values()`. An enum class is iterable; its metaclass is not. |
| Count members from the collected class set | Read `enum.__members__` on the same value. | `EnumType.__members__` is a property descriptor, not a mapping. Python raises `AttributeError: 'property' object has no attribute 'values'`. | Build the tuple of enum classes before you read `__members__`, and assert that a sample member is an instance of its enum. |
| Validate only that the name is declared | Checked membership in the union of all state names. | A name such as `ENTER` can belong to several stages, so an item could take a state of another stage. | Validate the `(stage, state)` pair in one function. |

## Results & Parameters

### Configuration

```python
def validate_target(stage: StageName, state: PipelineState | str) -> PipelineState:
    member = resolve_state(state)
    if not isinstance(member, enum_for_stage(stage)):
        raise ValueError(f"{member.value} is not a {stage.value} state")
    return member
```

### Expected Output

- `PlanningState.PLAN_WAIT == "PLAN_WAIT"` is true.
- `validate_target(StageName.PLANNING, "MERGE")` raises `ValueError`.
- A record written from a member equals the record written from the legacy string.
- A cross-stage target fails at construction.

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| Python 3.13 automation pipeline | Closed per-stage state enums for a typed work item | Verified: `StrEnum` equality, formatting, and JSON output equal the legacy literal; a cross-stage pair is rejected; `type(cls)` gives `EnumType`; iterating `EnumType` raises `TypeError`. |

## References

- [Pipeline stage order must have one executable authority](./architecture-pipeline-stage-order-is-semantic.md)
- [GitHub labels as a state vocabulary](./architecture-github-labels-as-state-vocabulary.md)
- [Python type hints and mypy patterns](./python-type-hints-and-mypy-patterns.md)
