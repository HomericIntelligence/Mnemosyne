---
name: frozen-candidate-test-fix-repin
license: BSD-3-Clause
description: "Keep a frozen production release candidate publishable after its promotion profile fails on test-only defects: apply narrow test-only fixes, re-pin the same promotion, and only publish after the re-check passes. Use when a frozen candidate fails a gated promotion profile on a flaky race or a deterministic test-expectation bug, when post-freeze merges must stay outside the candidate, and when a release tool would otherwise publish an untested tree."
category: ci-cd
date: 2026-12-21
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [release, freeze, candidate, promotion, test-fix, re-pin, publish-guard]
---

# Frozen Candidate: Test-Only Fix and Candidate Re-pin

## Overview

| Field | Value |
| ------ | ------ |
| **Date** | 2026-12-21 |
| **Objective** | Keep a frozen production release candidate publishable when its gated promotion profile fails on test-only defects, without changing the candidate by accident. |
| **Outcome** | A frozen candidate that fails its promotion profile on a flaky race or a deterministic test-expectation bug can be made publishable with narrow test-only fixes, a re-pinned promotion, and a green re-check. |

A release window can be pinned and then fail its own gate. A frozen candidate does not fail by design; the usual failures are test-only defects that were invisible before the candidate was frozen: a race in a test that patches a shared clock, and a deterministic test-expectation bug in a migration-comparison test that survived a first- or second-round fix. A product change after the freeze is not allowed. The narrow allowed exception is a test-only fix for the exact failure on the frozen head.

## When to Use

- A release candidate is pinned (a fixed head that the promotion profile must pass) and the profile fails.
- Every failing job is a test-only defect on that head: a flaky race, or a deterministic test-expectation bug whose failure is outside the product path.
- The freeze has been declared and other lanes must stop implementation work.
- A promotion PR exists to carry the candidate from the integration branch to the deployed branch.

Do not use this for a product defect on the frozen head. A product fix after freeze is out of scope for this skill; bring it back to the owner with a product-fix plan instead.

## Verified Workflow

### Quick Reference

```text
1. Freeze: record the candidate head; announce that no implementation merge may enter that release.
2. Triage failures: for each failing job, confirm it is a test-only defect and record its exact test and its expected invariant.
3. Test-only fixes: one narrow PR per defect, merged to the integration branch. No product changes.
4. Re-pin: update the same promotion PR's head to the new integration head. Do not replace the PR.
5. Re-check: run the full promotion profile on the re-pinned head.
6. Publish only after green: merge the promotion; the final CANDIDATE_SHA is the two-parent merge commit of the new promotion.
```

### Suggested Approach

1. **Freeze the candidate.** Record the candidate head and announce that no implementation may merge until the candidate publishes. Support lanes stop new work immediately. This is the rule, not a negotiation.
2. **Triage the failures.** For each failing job, identify the exact test and the invariant it asserts. The two canonical test-only defects:
   - A test that monkeypatches a shared clock and then rewrites a record non-atomically. An unrelated worker can trigger the fake writer while a read is in flight. Isolate the patched clock to the module under test, and write the fake record atomically.
   - A test that compares a pre-migration snapshot against a post-migration snapshot as raw ACL text. A migration that revokes privileges materializes owner-only ACLs or new column-scoped grants, so the raw subset check fails even though no effective grant was lost. Compare effective grants (or normalize owner-only and NULL ACLs) instead of raw text.
3. **Apply one narrow fix per defect.** Each fix is a separate, test-only PR on the integration branch. A fix may change only the test file and its fixture. Do not bundle product changes with the fix.
4. **Re-pin the same promotion PR.** Point the promotion PR at the new integration head. Do not open a second promotion PR; do not re-use the old PR's merge commit as the candidate. Every post-freeze merge must either be explicitly in the candidate or explicitly held out, and the release notes must say which. A later main commit does not invalidate the candidate, but a test-fix merge does change the candidate, so the head must be re-pinned.
5. **Re-check on the re-pinned head.** Run the full gated profile on the new head. Do not merge the promotion on the strength of the earlier green run.
6. **Publish only after green.** The final `CANDIDATE_SHA` is the two-parent merge commit of the re-pinned promotion. Do not cut, tag, publish, or run the production cut from any earlier head. If the candidate changed after the freeze was announced, say so in the one release-lane note that announces the freeze.
7. **Record the freeze and the disposition.** Announce the freeze, the re-pin, and the final candidate SHA in one place. The release lane owns the merge; support lanes verify evidence and stop new work.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | ---------------- | ---------------- |
| Publish from the frozen head | A frozen candidate that failed its profile was cut from the old head | The tree being published was never green | Re-pin the promotion, then publish from the new head |
| Bundle product fixes into the test fix | A product defect found during the profile was fixed alongside the test-only fix | The candidate now includes an unreviewed product change after the freeze | Keep test-only fixes strictly test-only; bring the product defect back to the owner |
| Merge the promotion on an earlier green run | A green run on the pre-fix head was reused as evidence | The profile never ran on the head that merged | Re-run the full profile on the re-pinned head |
| Replace the promotion PR | A new promotion PR was opened for the new head | The old promotion PR is still the record of the candidate; two PRs named the same release | Update the existing promotion PR to the new head |

## Results & Parameters

### Configuration

```yaml
freeze:
  scope: all support lanes and the integration branch after freeze
  stop_new_work: true
test_only_fixes:
  scope: the failing test file and its fixture only
  pr_per_defect: true
  product_changes_allowed: false
re_pin:
  promotion_pr: same
  candidate: two-parent merge commit of the re-pinned promotion
publish:
  gated_on: full gated profile green on the re-pinned head
  cut_from: the re-pinned promotion's merge commit
```

### Expected Output

- One narrow test-only PR per deterministic or flaky failure on the frozen candidate.
- A re-pinned promotion PR whose head equals the integration branch tip after the fixes.
- A green promotion profile on the re-pinned head, with no shard, no gated step, and no aggregate left pending.
- A release whose final `CANDIDATE_SHA` names the merged promotion commit, and whose release notes state whether the candidate changed after the freeze.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A production release train | Frozen candidate, gated promotion profile, two narrow test-only fixes | A frozen candidate failed its full promotion profile on a flaky race and a deterministic test-expectation bug; narrow test-only fixes landed and the same promotion PR was re-pinned; the re-pinned profile passed and the release published from the new final candidate. |

## References

- [immutable-release-publish-target-live-candidate](immutable-release-publish-target-live-candidate.md): guard the publish target against the live candidate.
- [release-outcome-verified-before-lane-close](release-outcome-verified-before-lane-close.md): verify the release object before closing the lane.
- [release-branch-two-parent-bridge-repair](release-branch-two-parent-bridge-repair.md): the two-parent promotion merge shape.
