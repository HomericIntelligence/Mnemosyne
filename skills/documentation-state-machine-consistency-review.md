---
name: documentation-state-machine-consistency-review
license: BSD-3-Clause
description: "Review architecture and design documents for state-machine consistency. Use when an aggregate page summarizes child-owned machines, a design doc defines states and transitions, or state names or transitions disagree across levels."
category: documentation
date: 2026-12-15
version: "1.2.0"
user-invocable: false
verification: verified-local
tags: [design-doc, state-machine, review, consistency, hierarchy]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/documentation-state-machine-consistency-review.history"
history-cleanup-date: "2026-09-20"
---

# Design Document State Machine Consistency Review

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-15 |
| **Objective** | Review an aggregate document and its child documents so the state-machine ownership and full machine contract agree |
| **Outcome** | Replaced a copied child machine with an owner table; the overview no longer drifts from its child |
| **Verification** | verified-local |

## When to Use

- A parent or aggregate page summarizes one or more child-owned state machines
- A design document defines both a type and a visual transition diagram
- State names or transitions in an overview differ from canonical child pages

## Verified Workflow

### Quick Reference

1. Inventory every child owner and its machine contract
2. Extract the canonical state set and transition paths from each child
3. Remove any copied chart from the aggregate page and link to the child
4. Set-compare the aggregate summary against each child
5. Cross-check the aggregate prose against each child contract
6. Validate links, anchors, and the documentation build

### Detailed Steps

1. Read each child document and list its machine states and transition paths
2. Find the aggregate page that summarizes those machines
3. Replace any copied machine with an owner table and a link to the child
4. Set-compare each summary state against the child diagram
5. Add entry, exit, and terminal paths to a missing child state
6. Verify that no state is orphaned or copied under a second identity
7. Cross-check aggregate prose against the child contract
8. Resolve links and anchors and rebuild the documentation

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Missing terminal transitions from serving | Added serving but only connected to running | No path to dead during active serving | Every active state needs direct terminal transitions |
| Claimed broken cross-references | Reported sections 8.3 and 8.5 as missing | They actually existed in the document | Verify cross-references by checking actual headers |
| Copy child machines into aggregate page | Reproduced a child diagram inside an area root | The root drifted from the child contract | Keep one authoritative machine per owner; the overview summarizes ownership and links out |

## Results & Parameters

Each owner holds one authoritative machine. The aggregate page owns no state,
transition, or authority. Set-compare summary states against the child diagram,
and cross-check the aggregate prose against each child contract.

A valid aggregate page links to child machines and links to the child pages
for every subject. An aggregate page must not silently replace that contract.
Missing states require entry, exit, and terminal paths, but a valid state
machine need not connect every non-terminal state directly to every terminal
state.

Before: an aggregate page copied a child machine and disagreed with it.
After: one owner, one authoritative machine, and an owner table with links.
