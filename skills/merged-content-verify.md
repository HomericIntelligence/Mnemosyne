---
name: merged-content-verify
description: "Confirm that merged work reached the target branch before you report completion. Use when a pull request merges before all intended commits land, when you add a follow-up commit after opening a PR, when a reviewer must confirm that specific content is on the base branch, when a squash merge puts the reviewed content under a new merge commit whose tree can also include base-branch advances, or when the merged commit message names a change that the merged tree does not contain."
category: tooling
date: 2026-12-29
version: "1.2.0"
user-invocable: false
tags: [pull-request, merge, verification, squash-merge, merge-tree, first-parent-diff, blob-identity, autosquash, follow-up-commit, base-branch, completion-evidence, race, commit-intent, reversing-commit]
---

# Verify the merged content, not the merged state

**Supporting cases:** [notes](./merged-content-verify.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Prevent a report that claims delivered content when the target branch holds an earlier version of the pull request, or a different content state. |
| **Outcome** | Successful. The missing content was found on the base branch and a follow-up pull request delivered it. The squash-merge branch reproduced the merge commit tree from the merge parent and the reviewed head, so a base-branch advance in four reviewed paths was distinguished from missing or altered content. A second case found that the squash-merge message kept the first commit's wording after a later commit reversed part of the change; the reversing commit and the merged tree decided the outcome. |

A pull request can merge while you are still working on it, or while the target
branch advances. This is common when a repository has auto-merge, a merge
queue, or a reviewer who merges on first sight. The merged result then contains
the **head commit at merge time**, combined with the target-branch state at
merge time, not your later commits.

A green check, a `MERGED` state, and a merge commit all prove that *something*
merged. None of them proves that your intended content merged. After a squash
merge, the reviewed head is also not an ancestor of the base branch, and the
merged tree can differ from the reviewed head when the base branch advanced.
The squash-merge message can also keep the wording of the first commit after a
later commit in the pull request removed or replaced part of that change.

## When to Use

- You opened a pull request and then made one or more commits to the same branch.
- The repository has auto-merge, a merge queue, or a fast reviewer.
- You must report delivered work, and the evidence includes a pull request URL.
- A reviewer or auditor asks whether a specific change is on the base branch.
- A previous task claims completion, and you must confirm the claim.
- The pull request was squash-merged, so the reviewed head commit is not an ancestor of the base branch.
- The base branch advanced after the review base, and the merge landed in the same files that the reviewed change touched.
- The merged commit message or title names a change that the merged tree does not contain.
- The pull request has several commits and the squash-merge message kept the first commit's wording while a later commit removed or replaced part of that change.
- You must decide whether absent merged content is a lost change or a deliberate reversal before you reopen an issue, re-land the change, or correct a record.

Do not use this for a pull request that is still open. Use the normal review
and merge-readiness checks for that state.

## Verified Workflow

### Quick Reference

```bash
# 1. Bind the branch and the base.
git fetch origin <base> --quiet
git rev-parse origin/<base>

# 2. Test whether YOUR commit is an ancestor of the base branch.
git merge-base --is-ancestor <your-commit> origin/<base> \
  && echo "content on base" || echo "content MISSING from base"

# 3. Confirm the actual file content, not only the commit graph.
git show origin/<base>:<path> | grep -c "<a distinctive marker from your change>"

# 4. Squash merge: the reviewed head is not an ancestor of the base.
#    Reproduce the merge result from the merge parent and the reviewed head.
git cat-file -p <merge-commit> | head -8        # parent lines show the merge type
git merge-tree --write-tree <merge-parent> <reviewed-head>
git rev-parse <merge-commit>^{tree}             # must equal the merge-tree output

# 5. Squash-merge message contradicts the tree: read the pull request commits.
gh pr view <n> --json commits --jq '.commits[] | "\(.oid[0:8]) \(.messageHeadline)"'
git log -1 <last-or-reversing-commit> --format=%B
```

### Suggested Approach

1. **Record the commit, not only the PR number.** A pull request is an
   identity that can merge an earlier head. The commit is the content.
2. **Test ancestry on the base branch for a merge commit or a fast-forward.**
   `git merge-base --is-ancestor` gives a direct answer when the base history
   keeps the reviewed commit. Do not use the pull request state as a
   substitute. A squash merge creates a new commit, so the reviewed head is not
   an ancestor of the base; use step 3 for that case.
3. **Reproduce the merge tree for a squash merge.** Identify the merge commit
   on the base branch and its parent, which is the base tip before the merge.
   Run `git merge-tree --write-tree <merge-parent> <reviewed-head>` and compare
   the returned tree object identifier with `git rev-parse
   <merge-commit>^{tree}`. The command exits 0 for a clean merge; a non-zero
   exit or a listed conflict needs manual inspection.
   - **Equal trees:** the merge commit is exactly the three-way merge of the
     merge parent and the reviewed head. The reviewed change set landed.
     Differences between the reviewed head files and the merge commit files
     are the base-branch advance, not missing content.
   - **Different trees:** diff the two trees with `git diff <merge-tree>
     <merge-commit>` to find content that a clean merge of the reviewed head
     and the merge parent would not produce. Treat it as unreviewed or altered
     content and report it.
   Do not rely on equal changed-path counts or equal line counts alone. A base
   advance in the same files can keep those counts while the file blobs
   differ. Do not diff the current base tip against the reviewed head to judge
   the merge; it contains unrelated changes.
4. **Check one distinctive marker in the file.** Read the merged file from the
   base branch and count a string that exists only in your change. A count of
   zero proves that the content is absent even when the commit is on the base.
   When the merge message states a change that the tree lacks, use step 5
   before you treat the change as lost.
5. **Check the pull request commit list for a reversal.** A squash merge
   collapses the pull request commits into one merge commit, and its message
   usually keeps the pull request title or the first commit's message. When the
   merged tree lacks content that the merge message states, read the pull
   request commits and the last commit's message before you treat the change as
   lost (see "When the merged message and the merged tree disagree").
   - A later commit that reverses the change is a deliberate removal. Verify its
     reason and do not re-land the change.
   - Without a later reversing commit, the content is missing. Continue with
     step 6.
6. **Compare the local diff against the base.** Run `git diff origin/<base>
   --stat` in your branch. A small or empty diff after a large change shows that
   the base already contains the work, or that the work never landed.
7. **Act on the result.**
   - Content is on the base: report delivery. You can remove the worktree.
   - Content is missing: your commit is not on the base. Rebase your branch onto
     the current base and open a follow-up pull request. Do not force-push an
     already-merged branch and expect a second merge.
8. **Do not close an already-merged pull request.** A pull request that already
   merged cannot close again. Use follow-up wording that does not add a
   closing keyword for it.
9. **Report the two states separately.** Say what merged and what did not. Do
   not collapse them into one success statement.

### When the pull request merges from a queue

A merge queue tests and merges the queue entry, not your live branch. A commit
you push after the queue accepts your entry does not join that entry. Select the
same verification: read the base branch and test your commit.

### When the merged message and the merged tree disagree

A squash merge collapses the pull request commits into one merge commit. The
merge commit message usually keeps the pull request title or the first commit's
message. A later commit in the same pull request can remove or replace part of
that change, and the merge message will not name it.

When the merged tree lacks content that the merge message or title states, list
the pull request commits before you treat the content as lost, reopen an issue,
or re-land the change:

```bash
gh pr view <n> --json commits --jq '.commits[] | "\(.oid[0:8]) \(.messageHeadline)"'
git log -1 <last-or-reversing-commit> --format=%B
git show <last-or-reversing-commit> -- <path>
```

- **A later commit on the pull request removes or replaces the change:** the
  change was a deliberate reversal. Read the message and verify the reason
  against the merged tree. Run the affected tests with the dependency or tool
  version that CI resolves, not only the version installed locally. Record the
  correction and close an issue that you opened for the missing change. Do not
  re-land the reversed change.
- **No later commit removes the change:** the content is missing. Use the
  recovery path below.

The pull request commit list and the merged tree are the evidence. The merge
commit message, the pull request body, and the first commit's message can
describe an earlier state of the branch.

### Recover missing content

```bash
# Rebasing drops the commit the base already has and keeps the rest.
git fetch origin <base> --quiet
git rebase origin/<base>
git log --oneline origin/<base>..HEAD   # required: the missing commits

git push --force-with-lease              # your own unmerged branch only
```

The rebase can skip a commit that the base already contains. That skip is
correct. Confirm that the remaining commit carries the content that the base
lacks.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Trust the pull request state | Read `state: MERGED` and the green checks, then reported the full change as delivered | The merge used the first head. A later commit never reached the base branch. | A merged state proves a merge, not your content |
| Trust the check results | Saw the documentation check pass and treated it as evidence for the later content | The check ran against the earlier head | Check results bind to a head commit, not to your intent |
| Read the commit list only | Listed the commits on the pull request | The list can show a single commit while your branch holds more | Compare the base branch content against your branch |
| Trust equal path and line counts after a squash merge | Compared the merge commit's first-parent diff with the reviewed diff and matched the 7 paths and line counts | The base branch had advanced in 4 of those files, so the merge commit blobs differed from the reviewed head even though the counts matched | Reproduce the merge tree with `git merge-tree --write-tree <merge-parent> <reviewed-head>` and compare it with the merge commit tree; do not claim identical content from diff counts |
| Treat the squash-merge message as the merged content | Read a merge commit message that named a dependency cap, saw that the merged tree omitted it, and reopened the closed issue | A later commit in the same pull request had deliberately dropped the cap and kept a narrower check; the squash message kept the first commit's wording | List the pull request commits and read the last or reversing commit's message before you call the change lost or reopen the issue; verify the reversal's reason on the merged tree |

## Results & Parameters

### Configuration

| Item | Value |
| ------- | ------- |
| Ancestry test | `git merge-base --is-ancestor <commit> origin/<base>` |
| Content test | `git show origin/<base>:<path>` and grep for a marker |
| Diff test | `git diff origin/<base> --stat` |
| Squash merge tree test | `git merge-tree --write-tree <merge-parent> <reviewed-head>` equals `git rev-parse <merge-commit>^{tree}` |
| Blob identity test | `git rev-parse <merge-commit>:<path>` against `<reviewed-head>:<path>`; explain any difference by the base advance |
| Commit-intent test | `gh pr view <n> --json commits` and `git log -1 <last-or-reversing-commit> --format=%B` to tell a deliberate reversal from a lost change |
| Recovery | `git rebase origin/<base>`, then a new pull request |

### Expected Output

- `content on base` when the commit is an ancestor of the base branch
- A non-zero marker count when the file content is present
- A small `git diff origin/<base> --stat` that contains only the new work
- For a squash merge, the merge-tree output equals the merge commit tree object identifier
- For content that the merge message names but the tree lacks, the reversing commit identifier and its reason
- A follow-up pull request URL when content was missing

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A repository | A documentation pull request merged before its second commit landed | See [notes](./merged-content-verify.notes.md) for the full sequence and the recovery. |
| A repository with squash-merged pull requests | A review lane confirmed a squash merge whose base advanced before the merge | The merge tree equaled the three-way merge of the merge parent and the reviewed head; 4 file blobs differed from the reviewed head only by the base advance. See [notes](./merged-content-verify.notes.md). |
| A repository with squash-merged pull requests | A verifier read a squash-merge message that named a dependency cap, found the merged tree without it, and reopened the closed bug | A later pull request commit had deliberately dropped the cap and kept a narrower guard; verification with the CI-resolved dependency version confirmed the reversal. See [notes](./merged-content-verify.notes.md). |

## References

- [Related: verify the commit exists before the pull request](verify-commit-landed-before-opening-pr.md)
- [Related: assess merged pull requests end to end](ci-cd-verify-merged-prs-end-to-end.md)
- [Related: unpushed fixes that never reach the PR](automation-review-loop-unpushed-fix-oscillates.md)
- [Related: external closure of a review artifact](review-exchange-head-refresh-carrier-repair.md)
- [Related: diffing worktree HEAD against a squash merge commit](git-worktree-parallel-execution-lifecycle.md)
