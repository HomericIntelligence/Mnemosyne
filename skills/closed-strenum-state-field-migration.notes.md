# Notes: closed-strenum-state-field-migration

Supporting evidence for the main skill. Not loaded during retrieval. Generalized; no host,
repository, issue, or path identifiers.

## Verified Python behavior (Python 3.13)

A standalone script verified each claim in the main entry. The script used two `StrEnum` classes
with a shared `ENTER` member, a stage-to-enum registry, and the `validate_target` gate.

| Claim | Result |
| ----- | ------ |
| `PlanningState.PLAN_WAIT == "PLAN_WAIT"` | true |
| `f"{PlanningState.PLAN_WAIT}" == "PLAN_WAIT"` | true |
| `json.dumps({"state": PlanningState.PLAN_WAIT})` | `{"state": "PLAN_WAIT"}` |
| `isinstance(PlanningState.PLAN_WAIT, str)` | true |
| `{type(e) for e in registry.values()}` | one element, class name `EnumType` |
| `tuple(dict.fromkeys(registry.values()))` | the two enum classes |
| `list(PlanningState)` | `[ENTER, PLAN_WAIT]` |
| `list(EnumType)` | `TypeError: 'type' object is not iterable` |
| `EnumType.__members__.values()` | `AttributeError: 'property' object has no attribute 'values'` |
| `validate_target(stage=PLANNING, state="MERGE")` | `ValueError` naming the other stage |
| `resolve_state(StageName.MERGE_WAIT)` | `ValueError` (a namespace `StrEnum` member is not a state) |

### The registry mistake, step by step

1. A stage-to-enum mapping holds enum **classes** as values.
2. `type(value)` where `value` is an enum class returns the metaclass `EnumType`, not the class.
3. A set comprehension over `type(value)` therefore holds one `EnumType` object.
4. Two later operations fail on that `EnumType` object, not on the enum class:
   - iteration gives `TypeError: 'type' object is not iterable`;
   - `__members__` gives the property descriptor and raises `AttributeError`.
5. The fix is `tuple(dict.fromkeys(mapping.values()))`. This keeps the distinct classes in
   mapping order.
6. An enum class itself is iterable in Python 3.13. Use `enum.__members__.values()` when the code
   must also work on a class obtained from a registry, because it is explicit about member order.

### Why a namespace `StrEnum` member is not a state

A pipeline stage identifier is also a `StrEnum`. A state resolver that accepts any `StrEnum`
member must still check that the member type is one of the state enum classes. If it does not,
`StageName.FINISHED` can pass through a generic `isinstance(value, StrEnum)` branch.

## The byte-stability rule

The migration keeps the state text stable because the state text is a durable contract:

- a journal record, label, or checkpoint stores the state name;
- an older binary reads that record after a rollback;
- a rename of a member value is a durable schema migration, not a refactor.

Member values therefore equal the legacy literals. The readability change belongs in the member
name only, or in a later change with an explicit migration plan.

## Count of the closed vocabulary

The member count of a closed state vocabulary comes from `__members__` on each enum class, not
from the union of names: several stages can declare `ENTER`. A source-derived pin test can assert
both numbers and the equality of each stage's enum members with its handler table.

## Deriving the member set from the handled-state source

- The handled-state set is the key set of the stage's state-to-handler dispatch table. The quoted
  literals in the stage module are not a complete source: a collaborator module can own most
  handlers, and the module only forwards to the table. A literal sweep of the module missed most
  handled states in the review case that produced this note.
- Entry states come from the entry branch. A branch that accepts both an empty state and one entry
  name, such as `state in ("", ENTER)`, must be enumerated too, and the dispatch filter that uses
  the same comparison belongs in the sweep.
- Substring matching is unsafe. A short state name can be a substring of longer compound state
  names, so a plain text sweep reports hits for a member that no handler owns. Use whole-token
  matching, and compare the result with the dispatch table.
- Pin both counts and the equality: each stage enum equals the dispatch-table keys plus its legacy
  members; the handled-state set equals the enum members; sum the member counts across enums and
  pin the total. The startup preflight enforces the equality at runtime; the test enforces it at
  review time.

## Legacy durable states

- A durable record stores the state name. When code removes a flow, durable items can still hold
  the removed state after a restart or a rollback to an older binary.
- The closed enum must include the removed state as a member, the stage must keep its handler or
  reroute branch, the handled-state set must include it, and a restart test must drive a durable
  item from that state to the reroute target.
- Keep the legacy member until the durable format ages out. A decision record states this
  retention rule. Without the member, validation rejects the resumed item and the reroute branch
  never runs.

## Cost model observed in the source work

- Comparison and branch sites: about 165. They need no edit after the `StrEnum` change.
- Direct state writes: about 34. Each becomes a validated transition call.
- History append sites: 6.
- Stage entry seeds that write a raw `"ENTER"`: 2, removed by the construction-time initial-state
  rule.

These counts show that the sweep is on the write side, which is why the `StrEnum` value choice
matters.
