---
name: composite-store-logical-id-fanout
license: BSD-3-Clause
description: "Route a logical-ID decision to every matching record across all stores behind a composite adapter. Use when storage adapters share content-derived identities, a decision names an identity instead of a storage handle, or cross-store duplicates remain open after one store accepts the decision."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [composite-store, fan-out, logical-id, stable-id, collision-policy, review-store, storage-adapter, occurrence-handle]
---

# Composite Store Logical-ID Fanout

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Apply one logical-ID decision to every matching record when a composite adapter reads and writes several stores. |
| **Outcome** | Verified in a focused review. Per-store fan-out passed while the composite boundary routed one shared identity to one store only. A direct probe showed that the second occurrence stayed open. |

## When to Use

- A composite adapter exposes one decision API over a selected store and a secondary or native store.
- A decision names a content-derived or stable logical ID instead of a unique storage handle.
- The same logical ID can occur in more than one store, in more than one placement bucket, or on duplicate records.
- A decision resolves one match, but another matching record remains open after readback.
- You need one collision policy for single-store and cross-store duplicates.

## Verified Workflow

### Quick Reference

Keep one policy at every layer. A stable ID fans out to every matching occurrence, or the API keeps a unique occurrence handle through parsing and routing.

```python
matches = [
    record
    for store in stores
    for record in store.find_by_logical_id(decision.logical_id)
]
if not matches:
    reject_before_mutation()
for record in matches:
    apply_to_occurrence(record.occurrence_handle, decision)
```

### Suggested Approach

1. **Separate identity from occurrence.** A stable logical ID identifies equivalent content. An occurrence handle identifies one record in one store. Do not replace the handle with the logical ID unless a decision for that ID reaches every occurrence.
2. **Apply the collision policy across the full composition.** Do not stop at the first store with a match. Do not use "if the selected store matches, exclude the secondary store". Partition the union of matching records, then send each record to its owning store.
3. **Validate before mutation.** Build the set of allowed IDs from all open occurrences. Reject an unknown ID before any reply, status change, or resolution write. Preserve existing `resolved` and reply fields when a decision fans out.
4. **Read back each store.** A successful write to one store does not prove that the composite read has zero unresolved occurrences. Query the composite read after the decision and check every matching record.
5. **Test the boundaries, not only each store.** Cover duplicate records in one store, the same ID in two placement buckets, and the same ID in two stores behind the composite adapter. For each case, assert that every occurrence receives the response and resolution decision, that readback has no open match, and that an unknown ID causes no mutation.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Fan out inside each store only | Each store fanned a shared ID to its own duplicate records, but the composite routed a decision to the selected store and excluded the secondary store when both matched | All per-store collision tests passed. The secondary store received no decision and its matching record remained open after readback | Check collision handling at the composition boundary too. One matching ID in one store does not exclude matching occurrences in another store |
| First-store-wins routing | Used the selected store as the preferred owner for an ID and sent the remaining stores only IDs absent from it | A shared ID could never reach the secondary store. Repeated decisions still left the same occurrence open | Use all matching occurrences, or retain unique occurrence handles through decision parsing and routing |
| Test one store in isolation | Exercised native duplicates and alternate-store duplicates separately | The defect existed only when both stores were composed behind one API | Add cross-store duplicate tests that inspect each store's write calls and the composite read result |

## Results & Parameters

### Configuration

```yaml
collision_policy: fan_out_all_matching_occurrences
decision_key: stable_logical_id
occurrence_identity: unique_store_handle
validation_scope: union_of_open_occurrences_before_mutation
required_tests:
  - duplicate_occurrences_in_one_store
  - same_id_in_two_placement_buckets
  - same_id_in_selected_and_secondary_stores
  - unknown_id_before_mutation
  - readback_after_each_write
```

### Expected Output

- Every matching occurrence receives the decision through its owning store.
- A stored response and resolution decision apply consistently to all matches.
- Composite readback shows no open occurrence for a resolved ID.
- An unknown ID raises or rejects before the first mutation.
- The cross-store probe shows nonempty decision calls at both stores and zero remaining open matches.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private review automation codebase | Focused re-review of one pull request head | Each store had passing collision tests. A direct probe with a selected store and a secondary store showed that the secondary store received no decisions and kept its matching record open. |
