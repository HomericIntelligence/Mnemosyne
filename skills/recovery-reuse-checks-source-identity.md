---
name: recovery-reuse-checks-source-identity
description: "Keep restart and reuse checks from accepting a completed result for a different input or execution selection. Use when a recovery path accepts a persisted stream, checkpoint, or cached result after a restart, an in-memory state reset, or a policy, selection, or source change, or when a configuration-change regression checks a later job instead of the restarted unit."
category: architecture
date: 2026-12-30
version: "1.2.0"
user-invocable: false
tags:
  - recovery
  - restart
  - idempotency
  - durable-state
  - source-identity
  - content-digest
  - selection-fingerprint
  - stale-result
---

# Recovery Reuse Checks Source Identity

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. Keep the headings and table
columns below so that the entry stays compatible with corpus retrieval. -->

## Overview

| Field | Value |
| ------- | ----------- |
| **Date** | 2026-12-30 |
| **Objective** | Prevent a recovery path from reusing a completed persisted result after the input, policy, roster, or effective selection changed. |
| **Outcome** | Operational. A stale completed participant result was accepted after a canonical input change because the recovery check compared policy and effective selection only. The probe failed until the source digest and revision joined the reuse predicate. |

## When to Use

- A restart or recovery path accepts a completed stream, checkpoint, cached result, or stored artifact for reuse.
- A completed record can be discovered before a start or reset path runs.
- An in-memory round state is cleared, but the durable record key stays the same across rounds or revisions.
- A policy, roster, provider, model, fallback default, or source revision can change between creation and recovery.
- A stored record carries its own configuration, selection, or source identity fields, and the recovery code compares only some of them.
- A test proves one recovery axis but does not show that each remaining axis rejects the record.
- A configuration-change regression checks only that a returned job has no resume session, or checks a later unit, instead of the first unit that must restart.

## Verified Workflow

### Quick Reference

```python
def record_is_reusable(stored, policy, selection, source) -> bool:
    return (
        stored.config_fingerprint == config_fingerprint(policy)
        and stored.provider == selection.effective_provider
        and stored.model == durable_model(selection)
        and stored.source_digest == source.digest
        and stored.source_revision == source.revision
    )
```

Apply this predicate on the recovery path before it accepts a completed record. Do not depend on the start path to invalidate the record.

### Suggested Approach

1. List every axis that defines result validity. Use these groups:
   - the policy or roster that selects the work;
   - the effective execution selection, including defaults and fallback values that the start path resolves;
   - the source identity, including the content digest and revision of the input that the result reviewed.
2. Resolve each expected value with the same helper that the start path uses. A comparison against configured fields alone can accept a record after a fallback default changes. A durable model normalization mismatch can also reject or accept an incorrect record.
3. Put all axes in one recovery predicate. Run this predicate before any "is the record completed" acceptance branch. A start or reset path that compares source identity does not protect a recovery path that reads the completed record directly.
4. Treat an in-memory state clear as local state only. If the record key is stable across input revisions, a completed record remains discoverable. Either include the source identity in the key, or reject the record in the recovery predicate, or remove or rotate the record when the input changes.
5. Fail closed on a missing field. A stored record without the source digest or revision is not reusable. Do not treat an absent field as a match.
6. Test each axis alone. Change only the roster, the participant selection, the aggregate selection, the fallback model, or the source revision. For each case, assert that recovery starts a fresh job at the first unit with no resume session and that no reused result enters the round. A later unit can be fresh for an unrelated reason when its own record is incomplete or missing, so an assertion on a later job's resume session can pass while the first completed unit stays reused. Check the restarted position and the round's accepted inputs. Remove each comparison in turn and confirm that its test fails.

### Prove a Regression Fails Without the Fix

Weaken only the guarded comparison and keep every helper symbol that the
regression imports. If the test imports a helper added by the same change, a
full revert of the change makes the test fail during import or setup with a
missing symbol. That failure does not prove that the guard rejects the record.
Edit the comparison to the earlier weaker behavior, keep the rest of the
change, and confirm that the test reaches its recovery assertion and fails
there.

Supporting evidence and the capture detail are in
[recovery-reuse-checks-source-identity.notes.md](recovery-reuse-checks-source-identity.notes.md).

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Compare configured policy fields only | The recovery predicate checked the configured roster and configured provider and model. A later fix added the missing configured role selection to the same fingerprint. | A member with no explicit model used a stage fallback. A fallback change left the fingerprint equal, so a completed record from the old effective model was accepted. | Adding configured fields does not close an inherited or fallback gap. Compare the stored effective provider and model to the selection that the start path resolves. |
| Compare selection but not source identity | The predicate checked the roster and the effective provider and model, and the start path compared the source digest. | A new input revision cleared the in-memory round state but kept a stable record key. Recovery ran before the start path and accepted the completed record for the previous input. | Include the source digest and revision in the recovery predicate. |
| Rely on the start path to reset changed records | The start path reset a record when the source or selection changed. | The recovery path accepted a completed record before the start path ran, so the reset never applied to that record. | Apply the same identity check on the recovery path, before acceptance. |
| Clear in-memory round state and assume fresh sessions | A state clear removed the round object, and the code expected a complete new round. | The clear did not rotate the durable key or remove completed records. The old completed records were still present for each stable key. | A local state clear is not durable invalidation. Change the key, the predicate, or the stored records. |
| Assert only that the next job has no resume session | Changed one axis in a regression test and checked that the next returned job had an empty resume session. | The next job was a later unit whose own record was incomplete. It was fresh for an unrelated reason, so the test passed while the first completed unit stayed reusable and its result entered the round. | Assert that recovery restarts the first unit and that no result from the old configuration enters the round. |

## Results & Parameters

### Configuration

```yaml
reuse_predicate_axes:
  - policy_or_roster_identity
  - effective_provider
  - durable_model_selection
  - source_content_digest
  - source_revision
required_tests:
  - change_each_axis_alone
  - assert_restart_at_first_unit
  - assert_fresh_job_with_no_resume
  - assert_no_reused_result_from_old_input
```

### Expected Output

- A changed axis rejects the completed record.
- Recovery starts a fresh job at the first unit with an empty resume session.
- A new result records the current source digest and revision.
- A stored record with an absent identity field is not reused.
- A regression that asserts only a later unit's resume state fails when recovery accepts the stale first unit.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Internal automation pipeline (identifier withheld) | Review of a persisted review-stream recovery path | The probe showed a stale completed participant accepted after an input revision and after a roster-only change. See [notes](recovery-reuse-checks-source-identity.notes.md). |

## References

- [plan-identity-rebind-before-review](plan-identity-rebind-before-review.md)
- [checkpoint-state-machine-resume](checkpoint-state-machine-resume.md)
- [architecture-pipeline-durable-state-ac3](architecture-pipeline-durable-state-ac3.md)
