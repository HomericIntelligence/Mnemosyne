---
name: force-push-preserve-foreign-commits
description: >-
  Update a shared branch without dropping a commit another author pushed. Use before a
  lease-protected force push when a concurrent author or agent may have committed to the same
  branch, when a commit shows your author identity but a different committer or a missing
  signature marks it foreign, when a push is rejected as non-fast-forward and the remote head is
  not your commit, when you must restore a foreign commit that a force push already removed, or
  when the remote branch may already be gone (for example, deleted on merge) and the expected head
  you read is empty.
category: tooling
date: 2026-12-15
version: "1.2.0"
user-invocable: false
tags:
  - git
  - force-with-lease
  - force-push
  - concurrent-authors
  - shared-branch
  - commit-restoration
  - empty-lease
  - shared-identity
  - signature-provenance
  - agents
---

# Preserve Foreign Commits Across a Force Push

## Overview

| Field | Value |
| ------- | -------- |
| **Date** | 2026-12-15 |
| **Objective** | Replace the history of a branch you share, without removing a commit that another author wrote. |
| **Outcome** | Successful. Three cases: two restorations verified by ancestry and by a content count, and one re-signed foreign commit verified by content. |

A lease proves which remote head you last saw. It does not prove who wrote the commits between
your base and that head. A replacement push that holds only your commits removes the work of
every other author on the branch.

A lease with an empty expected value is a different case. `--force-with-lease=refs/heads/<b>:` means
"the remote ref must not exist". If the branch was already deleted, the check passes, and the push
creates the branch again. This happens when `git ls-remote` prints nothing and a script pastes that
empty output into the lease.

A shared author identity adds a third case. In a repository where several actors commit under one
author identity, a commit from another actor can match your author name. Only the committer or the
signature state marks it as foreign.

## When to Use

- You are about to push with `--force-with-lease` to a branch that a concurrent author or agent can
  also push to.
- A commit in the branch range shows your author identity, but a different committer or a missing
  or invalid signature marks it as foreign.
- A push is rejected as non-fast-forward, and `git log` shows a remote commit that is not yours.
- A force push already ran, and you must decide whether it removed foreign work.
- A lane, worker, or subagent session reports that it "rebuilt the branch on a clean base".
- The pull request may have merged, and the host deletes the source branch on merge, so
  `git ls-remote` may return nothing for your branch.

## Verified Workflow

### Quick Reference

Print the commits that your replacement would remove, with their authors, committers, and
signature states:

```bash
git fetch origin <branch>
git log --format='%h author=%an <%ae> committer=%cn <%ce> sig=%G? %s' <your-base>..origin/<branch>
```

Rule: every commit in that range that is not yours stays. Put your work on top of it. Classify by
author, committer, and signature state together. With a shared author identity, another actor's
commit can match your author name and differ only in the committer (`%cn <%ce>`) or in a missing
or invalid signature (`%G?`).

Guard the expected value before every pinned push:

```bash
exp=$(git ls-remote origin refs/heads/<branch> | cut -f1)
[ -n "$exp" ] || { echo "remote branch is gone; do not push"; exit 1; }
```

### Suggested Approach

0. Check the expected value and the pull request state first. If `git ls-remote` prints nothing, or
   the pull request is no longer open, stop. Do not paste an empty value into the lease. An empty
   value lets the push create the deleted branch again. If that already happened, delete the stray
   branch at once with a lease pinned to the commit that you pushed, and say so in your report.
1. Fetch the branch and print the range above. Do this directly before the push, because another
   author can commit between the fetch and the push.
2. If every commit in the range is yours, a lease-bound replacement is authorized for those
   commits.
3. If one commit is foreign, do not replace it. Reset your work onto it or rebase onto it, then push.
   A fast-forward is preferable to a replacement.
4. If a foreign commit fails a required signature or provenance check (for example, `%G?` `N`, or a
   forge `invalid_signature` result), a push that keeps the object cannot pass the gate. Re-sign
   it, or rebuild its patch as a new signed commit on the current base. Then prove preservation by
   content, not by ancestry: compare the tree or the patch identity (`git patch-id --stable`) for
   the foreign change. State the re-sign in your report and on the pull request.
5. Verify the result in two ways:
   - Ancestry: `git merge-base --is-ancestor <foreign-commit> <new-head>` must succeed. After a
     re-sign, the foreign object is replaced by design; use the content check instead.
   - Content: the change the foreign commit added must still be present. Use a count or a focused
     test, such as the number of test functions in the file it changed.
6. If a foreign commit is already gone, restore it at once: reset your branch to that commit,
   re-apply only your own delta, and record the incident in your report and on the pull request.
   Do not leave the restoration implicit.
7. If the branch moved again before your push, repeat step 1. A lease that protects an object
   identifier you no longer own does not make the replacement safe.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Read the lease as authorization to drop commits | A lease-bound replacement push with the identifier of the lane's own previous push | The lease compares object identifiers. It answers "is the remote still where I left it", not "may I remove this work" | Classify the authors in the range before the push |
| Compare the rebuilt tree with the remote tree and declare it complete | A tree diff after the replacement push | A tree can hold a different fix at the same path and still look whole | Check ancestry, then check the content that the foreign commit added |
| Push again after the rejection | A second replacement push with a newer expected identifier | This repeats the same drop against a newer remote head | Fetch, integrate the foreign commit, then push |
| Pin the lease to the output of `git ls-remote` without checking it | `--force-with-lease=refs/heads/<b>:$exp` after the pull request had merged and the host had deleted the branch | `$exp` was empty. An empty expected value means "must not exist", so git accepted the push and created the branch again | Fail when `$exp` is empty, check that the pull request is open, then push |
| Restore by memory or by the pull-request diff | Rebuilding the lost change from the combined diff | The diff shows the combined change, not the author's separate commit | Restore from the fetched foreign commit identifier |
| Classify foreign commits by author name only | Read `%an %aemail` and treated every matching-author commit as your own | In a repository with a shared author identity, another actor's commit matched the author name. Only the different committer and the missing signature marked it as foreign | Read author, committer (`%cn <%ce>`), and signature state (`%G?`) together before the push |

## Results & Parameters

| Parameter | Meaning | Guidance |
| --------- | ------- | -------- |
| `<your-base>` | The commit your branch was built from | Use the merge base with the default branch, not your last push |
| `--force-with-lease=refs/heads/<b>:<oid>` | Expected remote head | Read `<oid>` from `git ls-remote` immediately before the push. It must not be empty |
| Ancestry check | Proof that a commit survives | Required after any replacement or restoration. After a re-sign, use the content check instead |
| Foreign-commit signal | Author, committer, and signature together | A different committer (`%cn <%ce>`) or a missing or invalid signature (`%G?` `N`/`U`, forge `invalid_signature`) marks a foreign commit when the author identity is shared |
| Preservation proof after a re-sign | Content, not ancestry | Ancestry breaks when a foreign commit is re-signed or re-applied; compare the tree or `git patch-id --stable` |

## Supporting Detail

See [notes](./force-push-preserve-foreign-commits.notes.md) for the evidence cases, the two checks
that caught the loss, and the report wording that makes an incident auditable.
