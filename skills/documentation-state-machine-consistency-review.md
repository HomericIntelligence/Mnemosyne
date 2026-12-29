---
name: documentation-state-machine-consistency-review
license: BSD-3-Clause
description: "Review architecture and design documents for state-machine consistency. Use when an aggregate page summarizes child-owned machines, a design doc defines states and transitions, a composed page must present a complete machine, state names or transitions disagree across levels, a brief prescribes a transition that the verified code and child machines do not support, or a documented machine for persisted state must agree with the code enum and the schema constraint on the stored state column."
category: documentation
date: 2026-12-29
version: "1.4.0"
user-invocable: false
verification: verified-local
tags: [design-doc, state-machine, review, consistency, hierarchy, composed-machine, issue-text-mismatch, correction-note, persisted-state, schema-constraint, code-enum]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/documentation-state-machine-consistency-review.history"
history-cleanup-date: "2026-09-20"
---

# Design Document State Machine Consistency Review

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-29 |
| **Objective** | Review an aggregate or composed document and its child documents, or a persisted-lifecycle document machine, so the state-machine ownership and full machine contract agree, and the page does not repeat a transition that the verified code cannot reach or a state the store cannot hold |
| **Outcome** | Replaced a copied child machine with an owner table; composed a truthful parent machine that excluded a brief-prescribed transition blocked by a code guard, with an in-page correction note; proved a persisted-lifecycle machine against the code enum and the stored state constraint |
| **Verification** | verified-local |

## When to Use

- A parent or aggregate page summarizes one or more child-owned state machines
- A design document defines both a type and a visual transition diagram
- State names or transitions in an overview differ from canonical child pages
- A page must present a complete composed machine built from child-owned contracts and verified code
- An issue text or brief prescribes a transition that the verified code and child machines do not support
- A design or architecture page defines the state machine for a persisted lifecycle and anchors its states on a code enum or state type
- The stored state column has its own schema constraint (a check constraint or database enum) that can disagree with the code enum
- The schema holds several state columns, and the page must claim only its own subject's states

## Verified Workflow

### Quick Reference

1. Inventory every child owner and its machine contract
2. Extract the canonical state set and transition paths from each child
3. Remove any copied chart from the aggregate page and link to the child
4. Set-compare the aggregate summary against each child
5. Verify each brief-prescribed transition against the write and its guard in the code
6. For a persisted lifecycle, set-compare the diagram nodes, the code enum members, and the schema constraint on the stored state column
7. Assign every other state column in the schema to its sibling owner and exclude it from this machine
8. Cross-check the aggregate prose against each child contract
9. Validate links, anchors, and the documentation build

### Detailed Steps

1. Read each child document and list its machine states and transition paths
2. Find the aggregate page that summarizes those machines
3. Replace any copied machine with an owner table and a link to the child
4. Set-compare each summary state against the child diagram
5. Add entry, exit, and terminal paths to a missing child state
6. Verify that no state is orphaned or copied under a second identity
7. Cross-check aggregate prose against the child contract
8. For a persisted lifecycle, read the schema definition or migration for the state column and list the values its constraint permits
9. Set-compare the diagram nodes, the code enum members, and the permitted column values. If they differ, the enum is not the durable truth: correct the anchor before you accept the machine
10. List the other state columns in the schema and name the sibling subject that owns each one. Do not include a sibling column's states in this machine
11. Keep the three-way comparison in the review record when the page prose stays at module level
12. Resolve links and anchors and rebuild the documentation

### Composed machines and brief-prescribed transitions

When the page contract requires a complete state machine (for example a
component index page), compose one machine from the child-owned contracts and
the verified code. The child page remains the owner of its machine detail; the
composed page summarizes the transitions and links to each child.

Check each transition that the brief or issue text names against the code
before you draw it. Find the write that sets the target state and the guard
that controls its source state. If a guard rejects a source state the brief
names, the transition is unreachable and the machine must not show it.

Example: a lifecycle brief names a stop-to-retired transition and states that
the code verifies it. The only write that sets the retired state sits behind a
guard that rejects every mutation on a stopped domain. The code supports retire
only from the states before the stop, and the stopped state is terminal.

Report an unsupported brief transition through both channels:

- Put a short correction note in the page that names the brief claim and the
  verified transition, and keep the page prose consistent with the diagram.
- Report the mismatch in the PR description.

Keep the correction note at module level: no file paths, symbol names, or line
numbers in architecture prose. Re-verify against the code at implementation
time. If the code later adds the transition, update the machine and remove the
note, and still report the result in the PR description.

### Persisted lifecycle machines

When the documented machine describes durable state anchored on a code enum
or state type, the enum is not the only declaration. The schema that stores
the state column declares its own permitted values (a check constraint or a
database enum). Read the persisted constraint and set-compare it with the enum
members and the diagram nodes.

If the enum and the stored constraint differ, the enum is not the durable
truth. Correct the anchor before you accept the machine. If the schema holds
other state columns, assign each one to its sibling subject and keep its
states out of this machine.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Missing terminal transitions from serving | Added serving but only connected to running | No path to dead during active serving | Every active state needs direct terminal transitions |
| Claimed broken cross-references | Reported sections 8.3 and 8.5 as missing | They actually existed in the document | Verify cross-references by checking actual headers |
| Copy child machines into aggregate page | Reproduced a child diagram inside an area root | The root drifted from the child contract | Keep one authoritative machine per owner; the overview summarizes ownership and links out |
| Repeat a brief-prescribed transition because the brief says code verifies it | Drew stop-to-retired from the issue text | The only write that sets the retired state sits behind a guard that rejects mutations on stopped domains, so the transition is unreachable; a child review verified the mismatch | Verify each prescribed transition against the write and its guard; show only reachable transitions, add an in-page correction note, and report the mismatch in the PR description |
| Accept a code enum as the durable state set | Set-compared the diagram with the code enum only | The enum and the stored column are separate declarations; the schema constraint can differ, or the enum may not be the persisted projection | Set-compare the enum members with the schema constraint on the stored state column before you accept the anchor |
| Claim every state column in the schema | Merged the values of sibling state columns into the documented machine | Sibling tables hold state for sibling subjects and their owners | Limit the machine to its subject's state column and leave each sibling column to its sibling page |

## Results & Parameters

Each owner holds one authoritative machine. An aggregate page that only
summarizes child machines owns no transition and links to the child owner. A
page whose contract requires a complete machine carries a derived composition
built from child-owned contracts and verified code; the child page still owns
the machine detail.

Set-compare summary states against the child diagram, and cross-check the
aggregate prose against each child contract.

A valid aggregate page links to child machines and links to the child pages
for every subject. An aggregate page must not silently replace that contract.
Missing states require entry, exit, and terminal paths, but a valid state
machine need not connect every non-terminal state directly to every terminal
state. An unreachable brief-prescribed transition is excluded from the diagram
and named in an in-page correction note.

For a persisted lifecycle, one state set must agree in three places: the
diagram nodes, the code enum members, and the schema constraint on the stored
state column.

Before: an aggregate page copied a child machine and disagreed with it, or
repeated a brief-prescribed transition that the code cannot reach.
After: one owner, one authoritative machine per child, a truthful composed
machine with links, and an in-page correction note for an unsupported claim.

### Configuration

```yaml
machine_state_sources:
  - child_owner_machines
persisted_state_sources:
  - diagram_nodes
  - code_enum_members
  - schema_state_column_constraint
sibling_state_columns: excluded_owned_elsewhere
```

### Expected Output

- One authoritative machine per owner, with the aggregate page linked to each child.
- For persisted state, a three-way state-set comparison recorded as review evidence, with each sibling state column assigned to its owner.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private documentation plan review (privacy-generalized) | Independent issue-plan review of a store architecture page anchored on a six-member code enum | The schema constraint on the state column allowed the same six values member-for-member; several other state columns belonged to sibling subjects. Evidence bound to the plan base commit; verdict GO with no required finding. See [documentation-state-machine-consistency-review.notes.md](documentation-state-machine-consistency-review.notes.md). |
