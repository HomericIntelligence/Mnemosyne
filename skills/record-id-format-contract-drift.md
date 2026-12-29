---
name: record-id-format-contract-drift
description: "When two components write and match the same record, identifier-format drift makes matching fail silently and produce permanent false positives. Use when: (1) a reconciliation, monitor, or dedup report never converges, (2) a recorded ID looks equivalent to an observed ID but never matches, (3) a mismatch survives every state change, or (4) you are about to normalize one side of a record comparison."
category: debugging
date: 2026-12-28
version: "1.0.0"
user-invocable: false
tags: [record-contract, id-format, silent-mismatch, reconciliation, reader-side-normalization, behavior-test, production-shape, scheduler-identifier]
---

# Record ID Format Drift Between the Writer and the Reader

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-28 |
| **Objective** | Find and fix a silent never-match between two components that share one record. |
| **Outcome** | Operational. A bare environment-variable ID was compared against a dotted query ID. Exact-match reconciliation reported the same false mismatch on every pass. Reader-side trailing-component matching, scoped by a parent ID, fixed it after a consumer survey. |

## When to Use

- A reconciliation, monitor, or dedup report never converges. The same mismatch appears on every pass.
- A recorded ID looks equivalent to an observed ID to a human reader, but never matches.
- A mismatch survives every state change: restarts, slot switches, re-registration.
- You are about to "fix" one side of a record comparison without knowing who else reads that field.

## Verified Workflow

### Quick Reference

```python
# Replace the two strings with the live values from each side.
recorded = "42"        # the value stored in the record (writer's shape)
observed = "1234.42"   # the value supplied by the comparison source (reader's shape)

def agree(a, b):
    if a is None or b is None:
        return a == b
    if "." in a and "." in b:
        return a == b                                     # both fully qualified: exact
    return a.rsplit(".", 1)[-1] == b.rsplit(".", 1)[-1]   # one bare: trailing component

print("match" if agree(recorded, observed) else "no-match")
```

```bash
# Survey every reader of the shared record field before choosing a normalization side.
grep -rn "<record-field-name>" --include='*.py' . | grep -v test
```

### Suggested Approach

1. Confirm the symptom is format drift, not logic drift. The mismatch is permanent, survives every state change, and both values look equivalent to a human. A transient mismatch usually means a race or a stale read. A permanent one means a contract.
2. Find the writer and the reader. Name the component that stores the record field and the component that supplies the comparison value. Note each value's provenance: process environment, scheduler query output, API response, or generated literal.
3. Survey all consumers of the field before choosing a normalization side. If the writer's value is externally fixed — a scheduler-provided environment variable, for example — normalize on the reader side. Changing the writer would alter a published record shape, which is a cross-release concern, and it would still not fix records already published.
4. Design the match rule to be false-match safe. Scope the comparison by a parent identifier — job, entity, namespace — so trailing-component equality cannot cross entities. Require full equality when both sides are fully qualified. Add an explicit near-miss guard: a bare "42" must not match "142".
5. Behavior-test against actual production shapes, not synthetic fixtures. The test set must include: bare vs dotted (match), both dotted and equal (match), both dotted and different (no match), near-miss components (no match), and missing values on either side. Fixtures that agree with each other prove nothing.
6. Verify the report converges after the fix. The persistent false positive disappears without weakening other checks: grace semantics, fail-open read behavior, and duplicate detection must stay intact.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Exact-string match across components | The writer stored a bare environment-variable ID; the reader compared it against a dotted query ID with string equality. | The strings never matched. Reconciliation reported the same false mismatch on every pass, and because no entity was ever observed, duplicate detection went blind. | Treat a record field shared by two components as a contract. Test it against real production shapes. |
| Change the writer to emit the reader's format | Considered as the first fix. | The writer's value comes from an external source it does not control. Changing it would alter a published record shape and still not fix records already published. | When the writer's source is externally fixed, normalize on the reader side after a consumer survey. |

## Results & Parameters

### Configuration

No runtime configuration. The copyable parameter is the match rule:

```text
both values None            -> match iff both None
one value None              -> no match
both fully qualified        -> require full equality
exactly one bare            -> compare trailing dot components; they must be equal
scope                       -> compare only within one parent ID (job, entity)
near-miss guard             -> "42" must NOT match "142"
```

### Expected Output

- The persistent false mismatch disappears from the report on the next pass.
- Near-miss IDs still mismatch; the guard case is green in tests.
- No other check weakens: grace semantics, fail-open reads, and duplicate detection stay intact.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal multi-model inference gateway | Allocation-reconciliation diagnosis, December 2026 | An operator-step record never matched its scheduler step across two slot generations. The mismatch persisted for days and blinded duplicate detection. A consumer survey found one non-test reader; reader-side trailing-component matching fixed it. See [notes](record-id-format-contract-drift.notes.md). |

## References

- [Canonical visible naming](canonical-visible-naming.md) — related boundary: keep one canonical spelling where a derivation grammar mangles it; different mechanism from a two-component ID-format contract.