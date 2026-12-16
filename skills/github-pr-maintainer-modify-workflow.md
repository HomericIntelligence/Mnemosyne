---
name: github-pr-maintainer-modify-workflow
description: "Handle GitHub PR workflow when a PR shows maintainerCanModify: false. Use when: (1) you need to fix an issue in a PR but the PR shows maintainerCanModify: false, (2) you're working on a promotion PR or a PR where you don't have direct write access to the branch, or (3) you're tempted to conclude that maintainerCanModify: false means the issue cannot be fixed."
category: tooling
date: 2026-12-15
version: "1.0.0"
user-invocable: false
tags:
  - github
  - pull-request
  - workflow
  - maintainer-can-modify
  - promotion
  - branch-access
---

# GitHub PR Workflow When maintainerCanModify is False

## Overview

When a GitHub PR shows `maintainerCanModify: false`, it does not mean the issue cannot be fixed. It means you should create a new PR instead of trying to modify the existing branch.

## When to Use

- You need to fix an issue in a PR but the PR shows `maintainerCanModify: false`.
- You're working on a promotion PR or a PR where you don't have direct write access to the branch.
- You're tempted to conclude that `maintainerCanModify: false` means the issue cannot be fixed.
- You encounter a PR where the author is different from the current user and the setting is `false`.

## Verified Workflow

### Quick Reference

```text
Setting: maintainerCanModify: false
Meaning: Cannot push commits to the PR's head branch through the GitHub API
Correct action: Create a new PR with the fix
Wrong action: Conclude the issue cannot be fixed
```

### Suggested Approach

1. Read the PR state and the `maintainerCanModify` setting:

   ```bash
   gh pr view <number> --repo <owner>/<repo> \
     --json state,maintainerCanModify,headRefName,baseRefName,author
   ```

2. If `maintainerCanModify: false` and you need to fix an issue:
   - Do not attempt to push to the PR's head branch.
   - Create a new branch from the base branch (usually `main` or `prod`).
   - Apply the fix to the new branch.
   - Create a new PR targeting the same base branch.
   - Reference the original PR in the new PR's description.

3. If the PR is already merged:
   - Check if the fix is already in the target branch.
   - If not, create a new PR with the fix targeting the current target branch.
   - Do not attempt to modify the merged PR.

4. For promotion PRs specifically:
   - Promotion PRs often have `maintainerCanModify: false` because they are automated.
   - If a promotion PR needs a fix, create a new promotion PR with the updated content.
   - The new PR should include all the fixes from the original promotion plus any additional fixes needed.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| 1 | Pushed commits to a PR branch when `maintainerCanModify: false` | The head branch is not writable through the API | Create a replacement branch/PR from the base branch instead |
| 2 | Concluded that `maintainerCanModify: false` makes the issue unfixable | The setting only restricts modifying the existing branch | Check the PR state and open a replacement PR with the fix |
| 3 | Tried to modify an already merged PR | Merged PRs cannot accept follow-up changes | Target the current base branch with a new PR |

## Results & Parameters

- Verify the PR state and setting with `gh pr view <number> --repo <owner>/<repo> --json state,maintainerCanModify,headRefName,baseRefName,author` before choosing a path.
- When `maintainerCanModify: false`, do not push to the PR's head branch; create a replacement branch/PR from the base branch and link back to the original PR.
- Expected result: the original PR remains untouched and the replacement PR carries the fix with a verified reference.

## Examples

### Example 1: Fixing a test failure in a promotion PR

**Scenario:** PR #7657 (a promotion PR) has a test failure. The PR shows `maintainerCanModify: false`.

**Wrong approach:** Conclude that the test failure cannot be fixed because the PR cannot be modified.

**Correct approach:**
1. Verify that the fix for the test failure exists in the main branch.
2. Create a new promotion PR that includes the fix.
3. The new PR should target the same base branch (e.g., `prod`).
4. Reference PR #7657 in the new PR's description.

### Example 2: Fixing an issue in someone else's PR

**Scenario:** You find a bug in PR #1234 authored by another user. The PR shows `maintainerCanModify: false`.

**Wrong approach:** Try to push a fix to the PR's branch.

**Correct approach:**
1. Create a new branch from the PR's base branch.
2. Apply the fix to the new branch.
3. Create a new PR targeting the same base branch.
4. Reference PR #1234 in the new PR's description and explain the fix.
5. Optionally, comment on PR #1234 to inform the author about the new PR.

## Related Skills

- `pr-drive-stop-on-already-merged`: Stop a review-and-merge drive when the target PR is already merged.
- `github-authority-receipt-resolution`: Resolve authority receipts to forge records during exchange delivery.