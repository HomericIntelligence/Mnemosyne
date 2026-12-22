---
name: release-branch-two-parent-bridge-repair
license: BSD-3-Clause
description: "Repair a release branch whose tip became a single-parent commit after a squash merge broke a two-parent promotion rule. Use one signed fast-forward bridge commit, or a no-content promotion pull request merged with the merge-commit method when a direct push is not permitted. Use when a promotion pull request shows merge conflicts or a topology gate fails although the release tree equals the checked integration tree."
category: tooling
date: 2026-11-30
version: "1.1.0"
user-invocable: false
verification: verified-live
tags:
  - release-branch
  - promotion
  - merge-topology
  - squash-merge
  - two-parent
  - bridge-commit
  - fast-forward
  - merge-commit
  - pull-request
---

# Repair a Release Branch After a Squash Merge Broke the Two-Parent Rule

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-30 |
| **Objective** | Make the next promotion merge clean and restore a two-parent release-branch tip without a force push. |
| **Outcome** | Operational. One signed bridge commit, pushed as a fast-forward with owner approval, restored the topology; the promotion pull request then showed as merged. In a later release where a direct push was not permitted, merging a no-content promotion pull request from the same integration commit with the merge-commit method produced the same two-parent bridge. |
| **Verification** | Verified live in two production releases. |

## When to Use

- The release branch is advanced only by a promotion pull request that must land as a two-parent merge, and the latest promotion landed as a squash. The tip then has one parent.
- A new promotion pull request shows `CONFLICTING`, but its head is a commit that is already on the integration branch, so the diff has no real conflict. The merge base is then an old integration commit, and files that the squash and later work both changed conflict.
- A topology gate (tip must have two parents, candidate must be an ancestor) fails on the next promotion.
- The release branch does not accept a direct push, but a promotion pull request can merge the checked integration commit into the branch.

Use a bridge only when the release tree equals the checked candidate tree. Do not use this for a content difference. If the tree of the release tip differs from the integration tree, fix the content through a normal promotion instead.

## Verified Workflow

### Quick Reference

```text
1. Prove the cause: parent count of the tip is 1; a trial merge of the
   candidate into the tip conflicts; the tip tree equals an older
   integration tree.
2. Pick the candidate C: the integration commit that passed the full
   checks. The bridge uses its tree.
3. If a direct push is permitted:
   a. Build one signed commit with parents (tip, C) and tree(C):
      git commit-tree -S <tree-of-C> -p <tip> -p <C>
      Use the author identity of the other signed commits and a sign-off line.
   b. Verify: two parents in the right order, tree equals tree(C), valid
      signature, the tip is an ancestor of the bridge.
   c. Get explicit owner approval for one direct push; the push bypasses the
      pull-request rule once.
   d. Push as a plain fast-forward (no force). Confirm the new tip.
4. If a direct push is not permitted:
   a. Confirm the release tip tree equals tree(C).
   b. Open or reuse a promotion pull request with base = tip and head = C.
      Confirm the host merge result has tree(C) with no content change.
   c. Merge with the merge-commit method only, pinned to head C:
      gh pr merge <PR> --merge --match-head-commit <C>
   d. Verify the new tip has parents (tip, C) and tree(C).
5. Close or note the superseded promotion pull request. The candidate C is
   now an ancestor of the release tip.
```

### Detailed Steps

1. Do not try to resolve the conflict in the promotion pull request. The controlled-ref shape has no place for a resolution commit, and the old merge-branch shape can be refused by policy.
2. The bridge keeps the release tree equal to the candidate tree. The release content is then exactly what the checks tested.
3. For a direct-push bridge, the tip has two parents after the push. A provenance check that needs a pull request for the tip can still fail until the next promotion pull request lands; that is expected and is recorded in the repair note.
4. For a pull-request bridge, use a pull request whose base is the single-parent tip and whose head is C. Check with `git merge-tree --write-tree <release-tip> <C>` (or the host merge result) that the merge tree equals tree(C) before the merge. If the result differs from tree(C), stop: this is a content difference, not a topology repair.
5. Merge a pull-request bridge with the merge-commit method and pin the head to C. Do not use the host default method, because a squash result repeats the single-parent defect. Read back the new tip: it must have parents `(tip, C)`, in that order, and tree equal to tree(C).
6. Tell every agent that opens promotion pull requests to use the merge-commit strategy, never squash, and to check the merge method before the merge.
7. Record the bridge commit, its parents, the merge method, and the approval on the tracking issue.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Merge as is | Merge the promotion pull request without a change | The host reported conflicts: the merge base was an old integration commit | Conflicts come from the tip topology, not from the pull request |
| Resolution branch | Rebuild a merge branch that carries a resolution | The promotion policy refused that branch shape | Keep the promotion head equal to the integration commit |
| Force push | Reset or force the release branch | Not allowed from an agent lane | Use one fast-forward bridge commit or a merge-commit pull request |
| Local identity | Take the author line from local git config | The config held a placeholder identity | Copy the identity of the existing signed commits |

## Results & Parameters

| Item | Value |
| ------- | ------- |
| Bridge parents | `(release tip, candidate)`, in this order |
| Bridge tree | the candidate tree |
| Direct-push path | fast-forward only, one time, owner approved |
| Pull-request path | base = release tip, head = candidate, merge-commit method only, head pinned to the candidate |
| Check after merge | two parents in order, tree equals tree(C), candidate is the second parent |
