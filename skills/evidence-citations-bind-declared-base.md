---
name: evidence-citations-bind-declared-base
license: BSD-3-Clause
description: "Derive the line citations and test receipts of an evidence artifact from its declared base commit, not from the ambient working tree. Use when an issue plan or review record declares a start or base commit and the local checkout may sit on another branch or older commit; when a reviewer reports citations that bind a stale checkout; or when a citation repair must re-audit every anchor and re-run receipts at the base."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - git
  - declared-base-commit
  - evidence-citation
  - stale-checkout
  - line-numbers
  - citation-audit
  - review-finding
  - worktree
  - git-show
  - plan-review
---

# Evidence Citations Bind the Declared Base Commit

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Make every repository line citation and test receipt in an evidence artifact resolve at the artifact's declared base commit, and repair a stale-citation review finding completely. |
| **Outcome** | Successful. The source session repaired a rejected plan by re-deriving every citation with `git show <base>:<path>`, classifying cited files against the stale checkout, and re-running the focused test suites in a detached worktree at the base; the reviewer accepted the repaired plan. |

An evidence artifact such as a plan, review record, or audit binds its repository claims to a
declared base, start, or target commit. A shared checkout can sit on another branch or on an older
commit. In that checkout, file content can be close to the base while line ranges, command forms,
and gate rules differ. The working tree is not evidence for the declared base.

## When to Use

- You write or revise an evidence artifact that declares a start, base, or target commit and cites repository `file:line` references.
- The local checkout may sit on another branch, a detached commit, or an older commit than the declared base.
- You verified that the remote default branch equals the declared base, but you did not compare `HEAD` with it.
- A reviewer reports a finding that one or more citations bind a divergent or stale checkout.
- A citation repair must decide which other anchors, command forms, or test receipts are still valid at the base.

## Verified Workflow

### Quick Reference

```bash
# 1. Compare the tree you read with the declared base.
git rev-parse HEAD
git rev-parse <base>

# 2. Read citations at the base without a checkout change.
git show <base>:<path> | grep -n "<stable-symbol-or-literal>"
git grep -n "<command-or-literal>" <base> -- <path>

# 3. After a stale-citation finding, classify every cited path.
git diff --name-only <stale-head> <base> -- <cited-paths>

# 4. Re-run receipts in a detached worktree at the base.
umask 022
git worktree add --detach <scratch>/base-wt <base>
git -C <scratch>/base-wt rev-parse HEAD    # must equal <base>
```

### Suggested Approach

1. **Bind the base before you read a citation.** Confirm that the declared base is on the target lineage (`git merge-base --is-ancestor <base> origin/<branch>`). Then compare `git rev-parse HEAD` with the declared base. An equality check on `origin/main`, an ancestry check, and a clean tree do not prove that the working tree is at the base. If `HEAD` differs from the declared base, stop using the working tree for citations.

2. **Read and cite from the base commit, read-only.** Use `git show <base>:<path>` with numbered output, or `git grep -n <base>`. Do not switch branches or change a shared checkout. Re-derive the exact ranges at the base. Check the full claim, not only the line number: a command name, flag, environment variable, or literal that exists in the stale tree can be absent at the base or can need different arguments. Prove a negative with a full-tree search at the base (`git grep <token> <base>`), not with a search in the working tree.

3. **After one stale-citation finding, re-audit every citation.** A reviewer report of one stale binding shows that the artifact was not derived from the declared base. The other anchors are suspect even when the reviewer did not name them. List each cited path and run `git diff --name-only <stale-head> <base> -- <cited-paths>`. A path that is byte-identical between the two commits keeps its line coordinates; a path that differs needs full re-derivation. Re-check non-line claims too: command forms, required flags, configuration values, counts, and gate rules.

4. **Re-run test receipts at the base.** A test pass from the stale checkout is not a receipt for the declared base, even when the test file bytes are equal. Create a detached worktree at the declared base commit, confirm that its `HEAD` equals the base, run the focused test commands, and record the command lines and passed counts. Use a standard umask such as 022: a checkout under a group-writable umask can materialize reviewed scripts with different modes and produce an unrelated mode failure. If the shared mount cannot support test fixtures that need extended attributes or ACLs, point the temporary directory at a filesystem that can. Remove the worktree after the run. When you borrow an interpreter from another checkout, first confirm that the imported package resolves inside the base worktree.

5. **Answer the finding with the corrected citation map.** For a review finding that required corrected citations, give the old binding, the base binding, and the base evidence for each repaired claim. State that every citation was re-audited and give the base test receipts. Publish the revised artifact through its normal exchange path and verify the read-back.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | --------------- |
| Trusted the remote-tracking check | Verified that `origin/main` equaled the declared base and that the base was an ancestor, then read line citations from the working tree. | The checkout `HEAD` was on another branch several commits behind the base. The content was close enough that several claims looked correct, but line ranges, a command literal, and a documentation citation did not resolve at the base. The reviewer rejected the plan. | An `origin/main` check does not prove that the working tree is at the base. Compare `git rev-parse HEAD` with the declared base; when they differ, derive citations from the base. |
| Copied command and flag forms from the stale checkout | Used a documented operator command and a validation command as written in the stale working tree. | At the base, the operator command literal had zero matches in the full tree, and the validation subcommand required arguments that the stale form omitted. The stale pages had a different command surface. | Re-derive command existence and required arguments at the base, not only line numbers. |
| Reused a test pass from the stale checkout as the base receipt | Reported a focused test pass from the working tree as verification at the declared start commit. | The run came from the stale checkout. Even when the test files are byte-identical, the receipt does not prove the base environment, and other files that the run reads can differ. | Re-run the focused tests in a base-pinned detached worktree and record the base receipt. |

## Results & Parameters

### Configuration

```bash
git rev-parse HEAD                                  # stale checkout: differs from <base>
git show <base>:<path> | nl -ba | sed -n '<start>,<end>p'
git diff --name-only <stale-head> <base> -- <paths> # identical paths keep their lines
umask 022 && git worktree add --detach <scratch>/base-wt <base>
```

### Expected Output

- `git rev-parse HEAD` equals the declared base before any working-tree citation is used.
- Each citation resolves at `git show <base>:<path>`, and each quoted command or literal exists at `<base>`.
- The diff against the stale checkout lists cited paths as either byte-identical or re-derived.
- The base worktree `HEAD` equals the base and each focused test command records its passed count.
- The repair answer contains the corrected citation map and the re-audit result for every anchor.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Anonymized repository with an issue-plan review exchange | Canonical plan comment declared a start commit; the shared checkout sat on an older branch | Round 1 was rejected for stale citations. Round 2 re-derived every citation with `git show <base>:<path>`, classified cited files with `git diff --name-only`, re-ran focused suites in a detached umask-022 worktree at the base (122, 84, and 1 passed), and received reviewer GO. See [notes](evidence-citations-bind-declared-base.notes.md). |

## References

- [git-unmerged-branch-file-access.md](git-unmerged-branch-file-access.md): reading cited content at an immutable revision and avoiding phantom-code conclusions.
- [verify-worktree-base-before-building.md](verify-worktree-base-before-building.md): start worktree work from the target branch and anchor edits on the worktree base.
- [planning-revising-after-nogo-verify-impl-not-signature.md](planning-revising-after-nogo-verify-impl-not-signature.md): re-sweep anchors that an amendment does not cite.
- [borrowed-python-env-runs-wrong-worktree.md](borrowed-python-env-runs-wrong-worktree.md): confirm which package a borrowed interpreter loads.
