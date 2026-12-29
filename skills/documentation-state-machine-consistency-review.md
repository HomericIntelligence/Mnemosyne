---
name: documentation-state-machine-consistency-review
license: BSD-3-Clause
description: "Review architecture and design documents for state-machine consistency. Use when an aggregate page summarizes child-owned machines, a design doc defines states and transitions, a composed page must present a complete machine, state names or transitions disagree across levels, or a brief prescribes a transition that the verified code and child machines do not support."
category: documentation
date: 2026-12-29
version: "1.3.0"
user-invocable: false
verification: verified-local
tags: [design-doc, state-machine, review, consistency, hierarchy, composed-machine, issue-text-mismatch, correction-note]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/documentation-state-machine-consistency-review.history"
history-cleanup-date: "2026-09-20"
---

# Design Document State Machine Consistency Review

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-29 |
| **Objective** | Review an aggregate or composed document and its child documents so the state-machine ownership and full machine contract agree, and the page does not repeat a transition that the verified code cannot reach |
| **Outcome** | Replaced a copied child machine with an owner table; composed a truthful parent machine that excluded a brief-prescribed transition blocked by a code guard, with an in-page correction note |
| **Verification** | verified-local |

## When to Use

- A parent or aggregate page summarizes one or more child-owned state machines
- A design document defines both a type and a visual transition diagram
- State names or transitions in an overview differ from canonical child pages
- A page must present a complete composed machine built from child-owned contracts and verified code
- An issue text or brief prescribes a transition that the verified code and child machines do not support

## Verified Workflow

### Quick Reference

1. Inventory every child owner and its machine contract
2. Extract the canonical state set and transition paths from each child
3. Remove any copied chart from the aggregate page and link to the child
4. Set-compare the aggregate summary against each child
5. Verify each brief-prescribed transition against the write and its guard in the code
6. Cross-check the aggregate prose against each child contract
7. Validate links, anchors, and the documentation build

### Detailed Steps

1. Read each child document and list its machine states and transition paths
2. Find the aggregate page that summarizes those machines
3. Replace any copied machine with an owner table and a link to the child
4. Set-compare each summary state against the child diagram
5. Add entry, exit, and terminal paths to a missing child state
6. Verify that no state is orphaned or copied under a second identity
7. Cross-check aggregate prose against the child contract
8. Resolve links and anchors and rebuild the documentation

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

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Missing terminal transitions from serving | Added serving but only connected to running | No path to dead during active serving | Every active state needs direct terminal transitions |
| Claimed broken cross-references | Reported sections 8.3 and 8.5 as missing | They actually existed in the document | Verify cross-references by checking actual headers |
| Copy child machines into aggregate page | Reproduced a child diagram inside an area root | The root drifted from the child contract | Keep one authoritative machine per owner; the overview summarizes ownership and links out |
| Repeat a brief-prescribed transition because the brief says code verifies it | Drew stop-to-retired from the issue text | The only write that sets the retired state sits behind a guard that rejects mutations on stopped domains, so the transition is unreachable; a child review verified the mismatch | Verify each prescribed transition against the write and its guard; show only reachable transitions, add an in-page correction note, and report the mismatch in the PR description |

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

Before: an aggregate page copied a child machine and disagreed with it, or
repeated a brief-prescribed transition that the code cannot reach.
After: one owner, one authoritative machine per child, a truthful composed
machine with links, and an in-page correction note for an unsupported claim.
