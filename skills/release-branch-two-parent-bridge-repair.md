---
name: release-branch-two-parent-bridge-repair
license: BSD-3-Clause
description: "Repair a release branch whose tip became a single-parent commit after a squash merge broke a two-parent promotion rule, with one signed bridge commit pushed as a fast-forward. Use when a promotion pull request shows merge conflicts against the release branch although its head is an already-integrated commit."
category: tooling
date: 2026-11-30
version: "1.0.0"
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
---

# Repair a Release Branch After a Squash Merge Broke the Two-Parent Rule

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-30 |
| **Objective** | Make the next promotion merge clean and restore a two-parent release-branch tip without a force push. |
| **Outcome** | Operational. One signed bridge commit, pushed as a fast-forward with owner approval, restored the topology; the promotion pull request then showed as merged. |
| **Verification** | Verified live in one release. |

## When to Use

- The release branch is advanced only by a promotion pull request that must land as a two-parent merge, and the latest promotion landed as a squash. The tip then has one parent.
- A new promotion pull request shows `CONFLICTING`, but its head is a commit that is already on the integration branch, so the diff has no real conflict. The merge base is then an old integration commit, and files that the squash and later work both changed conflict.
- A topology gate (tip must have two parents, candidate must be an ancestor) fails on the next promotion.

Do not use this for a content difference. If the tree of the release tip differs from the integration tree, fix the content through a normal promotion instead.

## Verified Workflow

### Quick Reference

```text
1. Prove the cause: parent count of the tip is 1; a trial merge of the
   candidate into the tip conflicts; the tip tree equals an older
   integration tree.
2. Pick the candidate C: the integration commit that passed the full
   checks. The bridge uses its tree.
3. Build one signed commit with parents (tip, C) and tree(C):
   git commit-tree -S <tree-of-C> -p <tip> -p <C>
   Use the author identity of the other signed commits and a sign-off line.
4. Verify: two parents in the right order, tree equals tree(C), valid
   signature, the tip is an ancestor of the bridge.
5. Get explicit owner approval for one direct push; the push bypasses the
   pull-request rule once.
6. Push as a plain fast-forward (no force). Confirm the new tip.
7. Close or note the promotion pull request. GitHub marks a pull request
   merged when its head becomes an ancestor of its base.
```

### Detailed Steps

1. Do not try to resolve the conflict in the promotion pull request. The controlled-ref shape has no place for a resolution commit, and the old merge-branch shape can be refused by policy.
2. The bridge keeps the release tree equal to the candidate tree. The release content is then exactly what the checks tested.
3. After the push, the tip has two parents. A provenance check that needs a pull request for the tip can still fail until the next promotion pull request lands; that is expected and is recorded in the repair note.
4. Tell every agent that opens promotion pull requests to use the merge-commit strategy, never squash, and to check the merge method before the merge.
5. Record the bridge commit, its parents, and the approval on the tracking issue.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Merge as is | Merge the promotion pull request without a change | The host reported conflicts: the merge base was an old integration commit | Conflicts come from the tip topology, not from the pull request |
| Resolution branch | Rebuild a merge branch that carries a resolution | The promotion policy refused that branch shape | Keep the promotion head equal to the integration commit |
| Force push | Reset or force the release branch | Not allowed from an agent lane | Use one fast-forward bridge commit |
| Local identity | Take the author line from local git config | The config held a placeholder identity | Copy the identity of the existing signed commits |

## Results & Parameters

| Item | Value |
| ------- | ------- |
| Bridge parents | `(release tip, candidate)`, in this order |
| Bridge tree | the candidate tree |
| Push | fast-forward only, one time, owner approved |
| Check after push | two parents, valid signature, tip is the bridge |
