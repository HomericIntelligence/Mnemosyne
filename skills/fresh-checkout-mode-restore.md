---
name: fresh-checkout-mode-restore
description: "Restore committed file modes after a fresh checkout or worktree before a mode-sensitive check, preserve the mis-moded checkout to triage or verify a mode-dependent defect, fix the staging harness that inherits the checkout mode, or gate a closeout at the merge commit. Use when: (1) a fresh clone, worktree, or checkout leaves tracked files group-writable (e.g. 0o664 instead of 0o644) and a mode-sensitive test or hook refuses the file; (2) the working tree has no edits; (3) an environmental mode mismatch is misread as a defect in the code; (4) you plan, triage, or verify an issue or fix pull request whose failing tests depend on the checkout's file modes — reproduce under the reported permissive umask and do not restore modes; (5) a validator refuses a mode-preserving staged copy (e.g. shutil.copy2 or cp -p) that inherited the checkout mode — set the expected mode in the shared staging helper and keep the expected-mode and digest tables strict; or (6) a closeout gate waits on an external fix merge — validate at the first mainline commit that contains the merge, not at the fix head."
category: tooling
date: 2026-12-29
version: "1.2.0"
user-invocable: false
verification: verified-local
tags: [git, checkout, worktree, file-modes, umask, mode-sensitive-tests, environment-face, mode-dependent-defect, reproduce-before-verifying, fix-pr-verification, staged-copy, closeout-gate, test-tier]
---

# Fresh Checkout File-Mode Restore and Reproduction

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Select the correct action for a mode-sensitive failure after a fresh checkout or worktree: restore committed modes, preserve the mis-moded checkout to triage or verify a mode-dependent defect, fix the staging harness, or gate a closeout at the merge commit. |
| **Outcome** | A fresh checkout left tracked files group-writable (0o664/0o775) where the committed mode was 0o644/0o755. The gate refused them. A restore from the committed mode fixed the tree without any code change; the same gate then passed. When the mode mismatch is the reported defect, the same restore masks it; reproduction with an explicit permissive umask keeps the failure visible at the base revision and at the fix head. A staged copy made with a mode-preserving copy inherits the checkout mode; the repair sets the expected mode in the shared staging helper and keeps the expected-mode and digest tables byte-identical. |

A checkout does not record file modes the way a commit does. On a fresh `git clone` or
`git worktree add`, the on-disk mode of every tracked file is the checkout
default — usually the umask, not the committed mode — so a repository that commits
0o644 or 0o755 files can come up group-writable. A mode-sensitive check then
refuses the file for a reason that has nothing to do with the code.

Two opposite goals can meet this failure. To unblock your own local gate on an unedited
tree, restore the committed modes. To triage an issue or verify a fix pull request whose
failing tests depend on the checkout modes, preserve the mis-moded checkout. A restored
tree, or a worktree created under the pinned umask 022, makes the base tests pass and
hides the defect.

A third goal decides the repair. When the mode-sensitive check validates a copy of
tracked files that the harness staged with a mode-preserving copy, the copy
inherits the checkout mode. The host umask then changes the test result. Fix the
staging helper so that the staged copy has the expected mode. Do not relax the
expected-mode or digest tables, and do not make a per-host restore the repair.

## When to Use

- You run a mode-sensitive check (a hook, a test, or a validation step) right after a fresh clone, worktree, or checkout, and it fails for a permission-style reason.
- No edit touched the file in question, and `git diff` is clean for it.
- The checkout was made on a shared mount or under a permissive umask (for example 0o002), which leaves 0o664 or 0o775.
- You are deciding whether a mode failure is a code defect or a face of the environment.
- You plan, triage, or verify an issue or a fix pull request whose failing tests depend on the checkout file modes.
- A validator refuses a file that the test harness copied from the checkout with a mode-preserving copy (for example `shutil.copy2` or `cp -p`), so the copied file has the checkout mode.
- You decide the closure gate for a fix that another issue or pull request owns.
- A pull-request pipeline is green while the failing module is outside its tier or the hosted runner uses a stricter umask.

## Verified Workflow

### Quick Reference

Select the branch before you change a mode:

```bash
# Branch A — unblock your own local gate on an unedited tree: restore committed modes.
git ls-files -s | awk '{print $1, $4}'
stat -c '%a' -- path/to/file

git ls-files -s | awk '$1=="100755" {print $4}' | xargs chmod 755
git ls-files -s | awk '$1=="100644" {print $4}' | xargs chmod 644

# Branch B — triage or verify a mode-dependent defect: preserve the failing checkout.
(umask 002; git worktree add --detach <repro-path> <revision>)
stat -c '%a' -- <known-100755-file>     # expect 775, not 755
git ls-files -s -- <known-100755-file>  # expect 100755

# Branch C — repair the staging helper and keep the reviewed tables strict.
git show <base>:<validator-script> | sed -n '/<table-start>/,/<table-end>/p' | sha256sum
git show <fix-head>:<validator-script> | sed -n '/<table-start>/,/<table-end>/p' | sha256sum

# Closeout gate — validate the merge result on the mainline, not the fix head.
git merge-base --is-ancestor <fix-merge-commit> origin/<main-branch>
stat -c '%a' -- <known-100755-file>     # expect 775 on the reported host condition
```

### Suggested Approach

1. Select the branch first. Branch A applies when you must make your own gate pass on an unedited tree. Branch B applies when the mode mismatch is the reported defect, or when you verify a fix pull request for it. Branch C applies when you repair a harness whose staged copy inherited the checkout mode. Do not mix the branches in one tree.
2. Branch A — restore committed modes:
   1. Confirm the failure is environmental. Check that no edit touched the file and compare the committed mode to the on-disk mode. A mismatch with an unedited file is the signature of a checkout artifact, not a defect.
   2. Restore committed modes from git metadata with the two sweeps above. Do not set modes from a directory default, and do not `chmod -R` a whole tree.
   3. Re-run the mode-sensitive check and record the command and the result. A pass after restore settles the classification: the gate was right about the tree, and the tree was the cause.
   4. If the check still fails after a correct restore, treat it as a real defect. Do not narrow the gate to pass, and do not re-order the restore until you understand why the check failed.
   5. Leave tracked content untouched. The restore changes file modes only. Never use a restore to hide a mode that a caller genuinely needs.
3. Branch B — preserve and reproduce the failing condition:
   1. Create the reproduction worktree with the reported creation umask, not the session's pinned umask. The umask pin (for example 022) governs files that the test runner creates; it does not change the checkout that a mode guard already reads.
   2. Assert the precondition with `stat -c '%a' -- <known-100755-file>` (775) and `git ls-files -s` (recorded 100755).
   3. Do not treat a green pipeline as a refutation. A module can be outside the pull-request tier (for example, nightly-only), and a hosted runner can create files with a stricter umask (for example 022). Read the test-tier list and the module's hosted status before you dismiss a host failure.
   4. Do not restore modes in the reproduction worktree. Run the exact failing node IDs at the base revision. Each must fail with the reported mode-refusal message.
   5. Run the full failing module at the base revision to enumerate siblings. A sibling module that passes at the base revision discharges that claim.
   6. To verify a fix pull request, create a second worktree at the fix head with the same creation umask. Run the same node IDs and the full module there. A fix tested only in a restored or umask-022 tree is not verified for this class.
   7. Keep test scratch separate. Put it on a local filesystem in an owner-only 0700 directory. The reproduction checkout can stay on the shared storage.
   8. When you plan an evidence/closeout disposition because another issue's approved plan and open fix pull request own the defect class, record the base-fail and fix-head-pass runs as the coverage evidence. Bind the closure gate to the first mainline commit that contains the fix merge, not to the fix pull request head: run the exact command there on the reproduction host condition, assert the `stat` precondition again, and require `0 failed` before you record the receipt and close. A merge whose content changed is then caught by the gate. Add the reframe trigger: if the pull request closes unmerged, or a node still fails after the merge, re-plan the residual implementation.
   9. When the fix pull request is open and its CI is red, read one failing job log and attribute the red to its own diff or to an unrelated cause. Record it as a delay risk. Do not change the reproduction evidence because of it.
4. Branch C — repair the staging harness:
   1. Find where the mode-sensitive check gets its file. When a harness copies tracked files into a temporary location with a mode-preserving copy (for example `shutil.copy2` or `cp -p`), the copied file inherits the checkout mode. The check then reads a mode that follows the host umask, not the committed mode.
   2. Set the expected mode on the staged copy in the shared staging helper. Use the mode that the check expects (for example, the reviewed program mode). Each host then stages the same mode, and a fresh umask-002 checkout passes without a restore.
   3. Keep the check's expected-mode and digest tables strict. Do not relax them to accept a group-writable mode, and do not make a per-host restore a prerequisite for the test suite.
   4. Prove that the reviewed contract did not change. Compare the expected-mode and digest table block between the base revision and the fix head: the blocks must be byte-identical. Then run the Branch B verification on the fix head.
   5. Check for a duplicate implementation when you select a closeout disposition. Two fixes to this class collide on the same staging-helper hunks in the harness module. Compare the open fix pull request's diff on the shared harness before you plan a second implementation.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Mode-sensitive checks before restoring | Ran the hooks and tests on a fresh worktree before comparing modes. | The gate refused group-writable files (0o664) where the committed mode was 0o644. | Compare committed modes to disk first; a mismatch on an unedited file is a checkout artifact. Restore from git metadata before the first mode-sensitive run. |
| Restored modes before triaging the reported defect | Applied the committed-mode restore on the reproduction tree, then ran the failing module at the base revision. | The mode-refusing tests passed after the restore. The defect looked fixed and the disposition would have inverted. | Select the goal first: restore only to unblock your own gate. When you triage or verify the defect, keep the mis-moded checkout. |
| Created the reproduction worktree under the pinned umask 022 | Ran `umask 022` before `git worktree add`. | The new checkout landed at 0o755 and the base tests passed. The pin shapes created files; it does not recreate the reported host condition. | Create the reproduction worktree under the reported defective umask and verify the mode with `stat` before the run. |
| Treated a per-host restore or a relaxed table as the repair | Proposed a per-host mode restore as the fix, or loosened the check's expected-mode table to stop the failure | A restore hides the defect on the next fresh checkout; a relaxed table accepts an unreviewed mode on every host | Set the expected mode on the staged copy in the shared staging helper; keep the expected-mode and digest table byte-identical. |
| Dismissed the host failure because the pull-request pipeline was green | Did not read the test-tier list or the module's hosted status | The module was outside the pull-request tier (nightly-only), and the hosted run at the issue revision failed only in unrelated shards | Read the test-tier list and the module's hosted status; a green pipeline does not refute a host-umask class. |

## Results & Parameters

### Configuration

```bash
# Branch A — restore committed modes for a local gate.
git ls-files -s | awk '$1 == "100755" || $1 == "100644" {print $1, $4}'
git ls-files -s | awk '$1=="100755" {print $4}' | xargs chmod 755
git ls-files -s | awk '$1=="100644" {print $4}' | xargs chmod 644

# Branch B — reproduce the reported host condition for triage or fix verification.
(umask 002; git worktree add --detach <repro-path> <revision>)
stat -c '%a' -- <known-100755-file>     # 775 at the defective condition
git ls-files -s -- <known-100755-file>  # recorded 100755

# Branch C — prove the repair keeps the reviewed contract strict.
# The staging helper sets the expected mode on the staged copy (for example,
# destination.chmod(expected_mode) after a mode-preserving copy).
git show <base>:<validator-script> | sed -n '/<table-start>/,/<table-end>/p' | sha256sum
git show <fix-head>:<validator-script> | sed -n '/<table-start>/,/<table-end>/p' | sha256sum
```

### Expected Output

- `git ls-files -s` shows the committed modes.
- Branch A: `stat -c '%a' -- <file>` matches each committed mode, and the mode-sensitive check passes with no content change.
- Branch B: the known executable shows 775 on disk while git records 100755; the failing nodes report the mode refusal at the base revision, and pass at a fix head created the same way.
- Branch C: the staged copy has the expected mode in a fresh umask-002 worktree; the two table-block hashes match; the exact command reports `0 failed` at the first mainline commit that contains the fix merge.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Fresh worktree on a shared mount | Workspace with `umask 002` | New worktree's tracked files came up 0o664/0o775. Mode-sensitive hooks failed. After the committed-mode restore, the hooks and tests passed on the same tree. |
| Detached worktree on a shared mount | Issue triage and fix verification with `umask 002` | At the base revision the full module reported 11 failed and 69 passed with the mode-refusal message. After the committed-mode restore the same 11 nodes passed. At the fix pull-request head in a second umask-002 worktree the same 11 nodes and the full module passed. Details in [notes.md](./fresh-checkout-mode-restore.notes.md). |
| Review and repair of a host-umask test harness | Plan review with read-only base and fix-head worktrees | The reviewed-mode and digest table block had the same SHA-256 at the base revision and at the fix head. The module was outside the pull-request tier (nightly-only), and the hosted run at the issue revision failed only in unrelated shards. The closeout gate runs at the first mainline commit that contains the fix merge. Details in [notes.md](./fresh-checkout-mode-restore.notes.md). |

## References

- [verify-worktree-base-before-building.md](./verify-worktree-base-before-building.md) — base the worktree on the target branch before building.
- [borrowed-python-env-runs-wrong-worktree.md](./borrowed-python-env-runs-wrong-worktree.md) — verify the borrowed environment against the worktree.
- [agents-pr-review-evidence-discipline.md](./agents-pr-review-evidence-discipline.md) — classify an environment face against a defect before remediating.
- [testing-shared-host-env-pinning-and-baseline.md](./testing-shared-host-env-pinning-and-baseline.md) — pin the scratch umask, TMPDIR, and PATH; the checkout mode is a separate condition.
- [planning-check-already-shipped-before-planning.md](./planning-check-already-shipped-before-planning.md) — evidence/closeout disposition when an open fix pull request owns the defect class.
