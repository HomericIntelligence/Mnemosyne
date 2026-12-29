---
name: closed-strenum-state-field-migration
description: "Replace a free-form string state field with a closed per-stage StrEnum whose member values equal the legacy strings. Use when: (1) a state field holds raw strings and you need runtime validation without a sweep of every comparison site; (2) a durable journal or label text must stay byte-stable across the change; (3) several stages share state names such as ENTER, so a membership check cannot prove the owning stage; (4) a startup preflight or equality guard requires each enum to equal the stage's handled states, or a durable record can still hold a removed state."
category: architecture
date: 2026-12-29
version: "1.1.0"
user-invocable: false
verification: verified-local
tags: [python, enum, strenum, state-machine, runtime-validation, migration, byte-stable, durable-journal, enum-registry, handler-dispatch-table, legacy-durable-state, preflight-equality]
---

# Closed StrEnum State Field Migration

**Supporting detail:** [notes](./closed-strenum-state-field-migration.notes.md)

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-29 |
| **Objective** | Add runtime validation to a free-form string state field without a sweep of every comparison site and without a durable-format change. |
| **Outcome** | One `StrEnum` for each stage, with member values equal to the legacy strings. Every equality test, format string, and serialized record keeps the same result and the same bytes. Only the write sites get a new call. |

A state field typed `str` accepts any text. A member of a `StrEnum` compares equal to its value, formats as its value, and serializes as its value. These properties give a closed vocabulary at runtime while the serialized state text stays the same. The member set comes from the code's authoritative handled-state source, not from a literal grep.

## When to Use

- A state field is typed `str`, and the valid states are string literals.
- An acceptance criterion says "reject a raw state string" or "reject a cross-stage state".
- A durable journal, label, or checkpoint writes the state text, and an older binary must read the same text after a rollback.
- Several stages declare the same state names, such as `ENTER` or `EVAL`. A name-only membership check cannot prove that the owning stage declares the state.
- The stage has a state-to-handler dispatch table, and the closed enum must list exactly the states it handles.
- A durable record can still hold the state text of a removed flow, and a restart must resume that item.
- An architecture test or a startup preflight fails when a stage's handled states differ from its enum members.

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

1. Derive the member set before you write the enum. Use the stage's state-to-handler dispatch table as the authority for handled states, add the entry states that the entry branch accepts, and add each legacy durable state. A literal grep of the stage module can miss states that a collaborator module handles, and substring matching adds false members: a short state name matches inside a longer compound state name. If you sweep literals, match whole tokens and compare the result with the dispatch table.
2. Define one `StrEnum` for each stage. Set each member value to the legacy literal. The comparison, format, and serialization properties then make every existing comparison site and every durable record correct with no edit.
3. Keep each removed-but-resumable state as a first-class member. A durable item can still hold the state text of a removed flow after a restart or a rollback. Include that legacy member in the enum and in the stage's handled-state set, keep its reroute branch, and add one restart test that resumes the state and asserts the reroute target. Record the retention rule until the durable format ages out.
4. Declare the closed union of the stage enums as a type alias. Map each stage to its enum. Build a reverse map from state name to owner stage for diagnostics only.
5. Validate the pair, not the member name alone. A name such as `ENTER` can exist in several enums. A validation function must take the stage and the state, resolve the member with `Enum[name]`, and reject a member that the stage enum does not own.
6. Put the transition in one method on the item. Validate the destination, append the history event, then set `stage`, `state`, and `updated_at`. A failed validation or a failed append must leave every field unchanged. Make the same-stage and cross-stage entry points thin wrappers of that one method.
7. Resolve the initial state at construction. Declare the field as `State | None = None`. In `__post_init__`, resolve `None` to the entry member of the stage, and validate a supplied value against the stage. Remove each empty-state branch in the stage module and in callers that filter on an empty state, such as `state in ("", ENTRY)`, and each raw `"ENTER"` seed.
8. Change only the write sites. A comparison site needs no edit. Each direct `item.state = X` becomes the transition call.
9. Pin the membership. Add a test that asserts each stage's enum members equal the dispatch-table keys plus its legacy members, that the startup preflight's handled-state set equals the enum members, and that each enum and the total vocabulary have literal member counts. A state added to the dispatch table without an enum member then fails the suite instead of the startup preflight.
10. Prove the bytes. Add one test that the exported record written from a legacy string equals the record written from the enum member.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Collect enum classes with `{type(e) for e in mapping.values()}` | Used `type()` to get the class of each enum in a registry. | `type()` of a class is its metaclass. The set held one `EnumType`, not the enum classes. A later `isinstance` test and a later iteration failed. | Use `dict.fromkeys(mapping.values())` to collect distinct class objects. |
| Iterate the collected "enum class" set | Wrote `for member in enum` over the set above. | The single element was `EnumType`. A class whose metaclass is `type` is not iterable. Python raises `TypeError: 'type' object is not iterable`. | Iterate the enum class with `enum.__members__.values()`. An enum class is iterable; its metaclass is not. |
| Count members from the collected class set | Read `enum.__members__` on the same value. | `EnumType.__members__` is a property descriptor, not a mapping. Python raises `AttributeError: 'property' object has no attribute 'values'`. | Build the tuple of enum classes before you read `__members__`, and assert that a sample member is an instance of its enum. |
| Validate only that the name is declared | Checked membership in the union of all state names. | A name such as `ENTER` can belong to several stages, so an item could take a state of another stage. | Validate the `(stage, state)` pair in one function. |
| Derive each enum from a string-literal grep of the stage module | Swept one stage module for quoted state names and made the enum members from the hits. | The stage handled its states through a dispatch table and a collaborator module, so the sweep missed most handled states; a substring match inside a longer state name also added a member that no handler owns. | Derive members from the state-to-handler dispatch table plus entry branches and legacy states, and match whole tokens if you sweep literals. |
| List only the states that the current code writes and handles | Removed a state of a deleted flow from the closed enum. | A durable record could still hold that state text; validation rejected it after a restart and the reroute branch never ran. | Keep a legacy durable state as a first-class member with its handler and a restart test until the durable format ages out. |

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
- The members of each stage enum equal its dispatch-table keys plus its legacy members.
- A state added to the dispatch table without an enum member fails the membership test.
- A resumed item in a legacy durable state reaches its reroute target.

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| Python 3.13 automation pipeline | Closed per-stage state enums for a typed work item | Verified: `StrEnum` equality, formatting, and JSON output equal the legacy literal; a cross-stage pair is rejected; `type(cls)` gives `EnumType`; iterating `EnumType` raises `TypeError`. |
| Typed-contract migration plan review, two rounds | Closed per-stage state enums with a startup handled-state preflight | Verified by review: round 0 failed because a literal sweep missed most handled states and omitted entry and legacy states; round 1 passed after each enum was derived from the dispatch table plus legacy members and pinned by an equality test. |

## References

- [Pipeline stage order must have one executable authority](./architecture-pipeline-stage-order-is-semantic.md)
- [GitHub labels as a state vocabulary](./architecture-github-labels-as-state-vocabulary.md)
- [Python type hints and mypy patterns](./python-type-hints-and-mypy-patterns.md)
