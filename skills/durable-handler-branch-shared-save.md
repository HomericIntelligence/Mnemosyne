---
name: durable-handler-branch-shared-save
description: "Keep a state-handler branch on the shared durable save and terminal check. Use when a job-result or event handler adds a condition that changes progress, a reloaded journal shows an old attempt count or phase, or a regression test checks only the in-memory object."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - durable-state
  - handler
  - early-return
  - save-path
  - journal
  - retry
  - reload-verification
  - terminal-state
  - state-machine
---

# Durable Handler Branches Must Reach the Shared Save Path

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-30 |
| **Objective** | Prevent a conditional branch in a state handler from returning early after an in-memory state change, before the shared durable save and terminal-phase check. |
| **Outcome** | Successful. The handler branch now falls through to the shared save and terminal check, and a reload-based regression test guards the persisted retry count and terminal failure. |

A state handler often has one shared tail: it checks for a terminal phase and it writes the durable record. If a new branch changes retry or progress state and returns its own updated object first, the caller can discard that object and reload the record. The in-memory state then shows the change, but the durable record keeps the old value.

## When to Use

- A job-result or event handler has one shared path that saves durable state and checks for a terminal phase.
- You add or review a branch for an exceptional or retryable input, such as empty output, a malformed result, or a transient failure, and that branch changes progress or counters.
- The branch returns an updated object before the shared save or before the terminal check.
- A reloaded record shows an old attempt count or old phase while the current in-memory object shows the new value.
- A regression test asserts only the returned in-memory object and does not reload the durable state.

## Verified Workflow

### Quick Reference

```python
# WRONG: the branch returns before the shared save and terminal check
if empty_output:
    panel = record_failure(panel, "empty_output", retryable=True)
    return Session(panel=panel)

# RIGHT: assign the branch result, then fall through to the shared tail
if empty_output:
    panel = record_failure(panel, "empty_output", retryable=True)
else:
    panel = accept(panel, result)
if panel.phase in {"failed", "cancelled"}:
    mark_terminal_failure(panel)
    return Session(panel=panel)
save_journal(panel)
return Session(panel=panel)
```

### Suggested Approach

1. Find the shared tail of the handler. Identify the one save call and the one terminal-phase check. List both outcomes: a terminal failure with no save, or a saved non-terminal state.
2. Assign state in each branch. Do not return from a branch that changes progress or retry state. Let that branch fall through to the shared tail.
3. Keep one save and one terminal check. Do not call the save function inside the branch. A branch-local save can skip the terminal check and can drift from the shared path.
4. Add a reload assertion to the regression test. Call the handler, then load the record from durable storage. Assert the persisted attempt count or phase on the reloaded object. The returned object does not prove durability.
5. Repeat the exceptional input. Assert that the second occurrence reaches the terminal failure or stop condition, sets the failure result, and creates no canonical result. Confirm that the journal is not left in a non-terminal state.
6. Reproduce a reported in-memory and reload difference before you change code. Record the reloaded value. If a review comment cites this failure, compare the in-memory value with the reloaded value on the reviewed head.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Early return from the exceptional branch | The branch recorded a retryable failure in memory and returned a new session object | The caller discarded the return value and reloaded the journal. The persisted attempt count stayed at its old value, and the terminal check did not run | Assign the branch state, then fall through to the shared save and terminal check |
| Regression that asserts only the returned object | The test checked the attempt count on the returned session | The test passed while a reload showed the old attempt count | Reload the durable record in the regression and assert the persisted value |
| Read the in-memory object after the handler | The in-memory object showed the new attempt count and a non-terminal phase | The durable record held the old attempt count, so a restart repeated the same retry | Compare the state before and after reload, not only the return value |

## Results & Parameters

### Configuration

Use the shared-tail structure for every branch that changes durable progress:

| Situation | Required behavior |
| ------- | ------------------ |
| Branch changes retry or progress state and falls through to the shared save | Reload shows the new attempt count or phase |
| Branch returns after the state change | Durable record misses the change; restart repeats it |
| Exceptional input repeats up to the retry bound | Reload shows terminal failure; no canonical result exists |
| Regression asserts only the in-memory object | A pass does not prove persistence |

### Expected Output

- The reloaded record shows attempt count 2 after the first exceptional result.
- The second exceptional result reaches terminal failure and leaves no canonical result.
- The handler writes no non-terminal record after the terminal failure.
- The regression test reloads the durable record and asserts each persisted value.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A private repository | A review-panel handler recorded an empty participant result as a retryable failure | The first fix changed in-memory state only. After the second fix, the reloaded journal showed attempt count 2 and the second empty result failed the round with no canonical result. Focused tests passed and the lint gate was green at the reviewed head. |

## References

- [parallel-decision-path-state-parity](parallel-decision-path-state-parity.md) — state-update parity before an early exit in a shared decision funnel.
- [architecture-pipeline-durable-state-ac3](architecture-pipeline-durable-state-ac3.md) — durable write ordering before a stage advances state.
