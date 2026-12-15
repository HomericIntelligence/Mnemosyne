---
name: force-push-preserve-foreign-commits
description: >-
  Update a shared branch without dropping a commit another author pushed. Use before a
  lease-protected force push when a concurrent author or agent may have committed to the same
  branch, when a push is rejected as non-fast-forward and the remote head is not your commit,
  or when you must restore a foreign commit that a force push already removed.
category: tooling
date: 2026-12-15
version: "1.0.0"
user-invocable: false
tags:
  - git
  - force-with-lease
  - force-push
  - concurrent-authors
  - shared-branch
  - commit-restoration
  - agents
---

# Preserve Foreign Commits Across a Force Push

## Overview

| Field | Value |
| ------- | -------- |
| **Date** | 2026-12-15 |
| **Objective** | Replace the history of a branch you share, without removing a commit that another author wrote. |
| **Outcome** | Successful. Two restorations verified by ancestry and by a content count. |

A lease proves which remote head you last saw. It does not prove who wrote the commits between
your base and that head. A replacement push that holds only your commits removes the work of
every other author on the branch.

## When to Use

- You are about to push with `--force-with-lease` to a branch that a concurrent author or agent can
  also push to.
- A push is rejected as non-fast-forward, and `git log` shows a remote commit that is not yours.
- A force push already ran, and you must decide whether it removed foreign work.
- A lane, worker, or subagent session reports that it "rebuilt the branch on a clean base".

## Verified Workflow

### Quick Reference

Print the commits that your replacement would remove, with their authors:

```bash
git fetch origin <branch>
git log --format='%h %an %aemail %s' <your-base>..origin/<branch>
```

Rule: every commit in that range that is not yours stays. Put your work on top of it.

### Suggested Approach

1. Fetch the branch and print the range above. Do this directly before the push, because another
   author can commit between the fetch and the push.
2. If every commit in the range is yours, a lease-bound replacement is authorized for those
   commits.
3. If one commit is foreign, do not replace it. Reset your work onto it or rebase onto it, then push.
   A fast-forward is preferable to a replacement.
4. Verify the result in two ways:
   - Ancestry: `git merge-base --is-ancestor <foreign-commit> <new-head>` must succeed.
   - Content: the change the foreign commit added must still be present. Use a count or a focused
     test, such as the number of test functions in the file it changed.
5. If a foreign commit is already gone, restore it at once: reset your branch to that commit,
   re-apply only your own delta, and record the incident in your report and on the pull request.
   Do not leave the restoration implicit.
6. If the branch moved again before your push, repeat step 1. A lease that protects an object
   identifier you no longer own does not make the replacement safe.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Read the lease as authorization to drop commits | A lease-bound replacement push with the identifier of the lane's own previous push | The lease compares object identifiers. It answers "is the remote still where I left it", not "may I remove this work" | Classify the authors in the range before the push |
| Compare the rebuilt tree with the remote tree and declare it complete | A tree diff after the replacement push | A tree can hold a different fix at the same path and still look whole | Check ancestry, then check the content that the foreign commit added |
| Push again after the rejection | A second replacement push with a newer expected identifier | This repeats the same drop against a newer remote head | Fetch, integrate the foreign commit, then push |
| Restore by memory or by the pull-request diff | Rebuilding the lost change from the combined diff | The diff shows the combined change, not the author's separate commit | Restore from the fetched foreign commit identifier |

## Results & Parameters

| Parameter | Meaning | Guidance |
| --------- | ------- | -------- |
| `<your-base>` | The commit your branch was built from | Use the merge base with the default branch, not your last push |
| `--force-with-lease=refs/heads/<b>:<oid>` | Expected remote head | Read `<oid>` from `git ls-remote` immediately before the push |
| Ancestry check | Proof that a commit survives | Required after any replacement or restoration |

## Supporting Detail

See [notes](./force-push-preserve-foreign-commits.notes.md) for the evidence case, the two checks
that caught the loss, and the report wording that makes an incident auditable.
