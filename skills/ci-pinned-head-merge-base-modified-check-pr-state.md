---
name: ci-pinned-head-merge-base-modified-check-pr-state
description: "Diagnose a failed head-pinned pull-request merge. Use when `gh pr merge --match-head-commit <sha>` fails with a GraphQL 'Base branch was modified. Review and try the merge again' error, the PR is a promotion or release merge with a fixed merge contract, and you must decide whether to retry, rebuild, or stop."
category: ci-cd
date: 2026-12-10
version: "1.0.0"
user-invocable: false
verification: unverified
tags: [github, gh-pr-merge, match-head-commit, base-branch-modified, promotion-pr, superseded-pr, merge-contract]
---

# Head-Pinned Merge Fails With "Base branch was modified"

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-10 |
| **Objective** | Decide correctly after a head-pinned merge fails because the base moved. |
| **Outcome** | Operational. One observed case: the PR was already closed, and a newer promotion PR had advanced the base. |

The error text says "try the merge again". That advice is wrong for a pinned promotion PR. The
merge contract fixes the head commit and the expected base commit (the first parent). A moved base
breaks that contract. A retry cannot succeed, and the PR may no longer be open.

## When to Use

- `gh pr merge N --merge --match-head-commit <sha>` returns `Base branch was modified`.
- The PR promotes one exact commit from one branch into a release branch, and its description
  states the base commit and the expected merge parents or tree.
- A person or another agent ran the merge by hand, and you must say what happened next.

## Verified Workflow

### Quick Reference

```bash
gh pr view N --json state,baseRefOid,headRefOid,mergeStateStatus,labels
git fetch origin <base> --no-tags && git rev-parse origin/<base>
git log --oneline -5 origin/<base>
```

### Suggested Approach

1. Read the PR `state`. If it is `CLOSED` or `MERGED`, stop. Nothing is left to merge.
2. Compare the PR `baseRefOid` with the live base tip. If they differ, find the commits between
   them. A newer promotion commit on the base means this PR is superseded.
3. If the PR is open and the base moved for an unrelated reason, the old merge contract is void.
   Rebuild the promotion from the new base, or get an updated contract. Do not retry the pinned
   command and do not drop `--match-head-commit` to force it through.
4. Report the live base commit, the PR state, and the superseding change. Keep the old promotion
   branch until its owner decides, because it can hold evidence.
5. A transient race on an unpinned ordinary merge is different. A single retry after a refresh is
   fine there. Serialize parallel merges.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Retry as the message says | Re-run the same pinned merge. | The base had moved and the PR was closed. | Read PR state and base first. |
| Treat it as a CI problem | Look at check results for a cause. | Checks were not the cause. | This error is about base drift, not checks. |

## Results & Parameters

- Signal: `baseRefOid` of the PR differs from the live base tip, or `state` is not `OPEN`.
- Action: stop for a superseded PR; rebuild for an open PR with a moved base.
- Evidence limit: one observed case; the cause is inferred from PR state and base history.
