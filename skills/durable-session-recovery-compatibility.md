---
name: durable-session-recovery-compatibility
description: "Reject a stored session or stream record on a recovery path until every compatibility field matches the current policy. Use when: (1) a durable store recovers completed sessions, streams, or checkpoints directly instead of the normal create-or-reset path, (2) a stored compatibility fingerprint covers only one role or policy component, (3) a provider, model, roster, or plan change still reuses an old completed result, or (4) a recovery-path regression checks only that some next job exists."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - durable-state
  - session-recovery
  - compatibility-check
  - fingerprint
  - resume
  - recovery-path
  - stale-result
  - regression-test
  - review
---

# Durable Session Recovery Compatibility

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Stop a recovery path from accepting a stored completed session or stream record whose identity does not match the current policy. |
| **Outcome** | Operational. A review found a compatibility fingerprint that omitted one role and a recovery path that compared only one field. A scratch regression showed that a change to the omitted role reused the old completed result. |
| **Verification** | verified-local. A focused regression failed when the comparison was removed and passed when it was restored. The complete role coverage was shown with a scratch test that accepted a stale aggregate result. |

## When to Use

- A durable store persists per-role session or stream records and can recover a completed record directly.
- The normal start path resets an incompatible record, but a restart, hydration, replay, or recovery path reads the stored record before that start path runs.
- A compatibility fingerprint is built from part of the policy, for example the participant reviewers only, and omits another role or an inherited default.
- A provider, model, roster, or plan change still reuses the old completed result.
- A recovery regression asserts only that the stage returns a job, not which role or slot the job belongs to.

## Verified Workflow

### Quick Reference

```text
identity = {
  role,
  provider,
  model,
  complete policy or roster fingerprint,
  plan revision and plan fingerprint,
}
normal start path: compare identity -> reuse or reset
recovery path:     compare the same identity -> accept or start a fresh job
```

### Suggested Approach

1. List every path that can admit a stored record. Include the normal start-or-reset path and each recovery, hydration, replay, and accept path. A guard on the normal path does not cover a recovery path that reads the store directly.
2. Put the compatibility predicate in one owner. Compare every field that the store persists when it creates the record: role, provider, model, the complete policy or roster fingerprint, and plan revision and plan fingerprint. Both the start path and the recovery path call this predicate.
3. Make the fingerprint cover every component of the current policy. A review panel, for example, can have participant reviewer slots and a separate aggregator role. A fingerprint that contains only the reviewer slots does not detect an aggregator provider or model change. It also misses a slot with an unset selection when a global default changes the effective provider. Include all roles in the fingerprint, or compare the stored provider and model directly.
4. Return a fresh job for the applicable role after a mismatch. Do not accept the stored record as a partial result. A rejected or incompatible record must not become an approval or a published verdict.
5. Add one recovery regression for each compatibility field and for each role that has its own selection. Complete the stored record, change only that field, and assert that the recovery path starts a fresh job for the correct role or slot with an empty resume session identity. Assert the exact job descriptor or role. A weak assertion that only checks that a job exists can pass because a sibling slot is a different job.
6. Prove that the regression fails without the check. Remove or disable the compatibility check in an isolated checkout, run the focused regression, and confirm that it fails because the old record is accepted. Restore the check and confirm that the test passes. See [agents-pr-review-evidence-discipline](agents-pr-review-evidence-discipline.md) and [testing-non-vacuous-regression-guards-behavior-unchanged](testing-non-vacuous-regression-guards-behavior-unchanged.md).
7. On review, re-check the complete acceptance criterion, not only the named bug. If a fix adds a comparison for one field, list the other fields that the criterion names and test each one on the same recovery path. Apply the comparison to every role that shares the store.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Repair only the reported field | Added a fingerprint comparison for the reviewer roster on the recovery path | The fingerprint omitted the aggregator role. A change to the aggregator provider and model still reused the completed aggregate record | Include every role and every selection component in the compatibility identity |
| Rely on the normal start path | Assumed the start-or-reset comparison would reject the old record | The recovery path read the completed record before the start path ran | Check compatibility at the recovery entry point too |
| Assert that recovery returns a job | The regression only asserted that the next result was a job request | The next sibling slot was a different job, so the test could pass while the stale first slot result was reused | Assert the exact role or slot and the empty resume session identity |
| Fingerprint one policy component | Built the fingerprint from the reviewer slots only | An adjacent role and an inherited default were not in the fingerprint | Fingerprint the complete selection policy or compare each stored field |

## Results & Parameters

### Configuration

```yaml
recovery_compatibility:
  compare_on_normal_start: true
  compare_on_recovery: true
  identity_fields:
    - role
    - provider
    - model
    - policy_fingerprint
    - plan_revision
    - plan_fingerprint
  mismatch_action: start_fresh_job
  accepted_states: [completed]
```

### Expected Output

- A matching completed record is reused on the normal path and on the recovery path.
- A mismatched record on the recovery path is rejected. The stage starts a fresh job for the applicable role or slot with no resume session identity.
- A focused regression fails when the compatibility check is removed and passes when the check is present.

## References

- [Shared predicate for gate and discovery parity](shared-predicate-gate-discovery-parity.md)
- [Engine argument compatibility before launch](engine-argument-compat-before-launch.md)
- [PR review evidence discipline](agents-pr-review-evidence-discipline.md)
- [Non-vacuous regression guards](testing-non-vacuous-regression-guards-behavior-unchanged.md)
