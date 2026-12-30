---
name: verify-commit-landed-before-opening-pr
description: "Check that a commit exists before you create a pull request. Use when a commit command prints several hook lines but no confirmation, the commit was piped into a filter and chained to a push, and the subsequent pull-request creation fails with a message that the branch has no commits relative to the base. Also use when the aborting hook is a rejecting gate such as a type checker rather than a formatter rollback, when the commit runs in the background and its hook process is still alive, or when worktree edits during a hook run cause a stash-conflict abort."
category: tooling
date: 2026-12-30
version: "1.2.0"
user-invocable: false
tags: [git, pre-commit, commit-abort, hook-modifies-files, pull-request, ruff-format, rolled-back-fixes, exit-code, pipeline, force-with-lease, background-commit, stash-conflict]
---

# Verify That the Commit Landed Before You Open a Pull Request

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-22 |
| **Objective** | Recognize that a commit command aborted although its output looks like normal hook progress, then re-stage and re-commit before a pull request. |
| **Outcome** | Successful. Identified the cause from complete hook output, re-staged the formatter edits, and the pull request was created. |

A commit hook that reformats a file aborts the commit, but this abort is easy
to miss. The hook reports `Failed - files were modified by this hook`. When the
same run also carries an unstaged change, the hook framework stashes it,
cannot re-apply the formatter edit, and rolls back its own fix. The working tree
then looks unchanged, the trailing hook suite can report `Passed`, and a
truncated output view shows no error. The commit does not exist. The next
branch push succeeds, and pull-request creation fails with a message such as
"No commits between \<base\> and \<head\>".

A second mechanism produces the same failure without a formatter rollback. A
command that pipes the commit through `tail`, `grep`, or `head` replaces the
commit's exit status with the last filter's status. A chained `&& git push`
then runs after the gate aborted the commit and publishes the base head. A
rejecting gate such as a type checker leaves the tree unchanged; the evidence
is a diagnostic in the complete log, not a hook edit.

A background commit adds an in-flight state. While the commit process is alive,
the new commit does not exist yet and no abort exists yet. A hook suite can
take minutes and can run more hook stages after the first suite reports
`Passed`; a `git log` check during that window shows the old head. A background
run also makes the worktree shared with a live hook process: the hook framework
stashes unstaged changes when the run starts, so an edit made during the run
can abort at the stash restore, and a test hook collects the live worktree.

## When to Use

- A commit command printed hook results but no commit summary line, and the
  exit status was not checked.
- Pull-request creation fails with "No commits between \<base\> and \<head\>".
- A branch push appears successful but the remote branch equals the base.
- The output ends at a passing hook with no failure visible near the end.
- A commit command is piped through `tail`, `grep`, or `head` and chained with
  `&&` to `git push`.
- The aborting hook is a rejecting gate that names a diagnostic, and the tree
  has no formatter edits.
- A commit runs in the background because its hook suite takes minutes, and you
  poll `git log` to decide whether it landed.
- The hook process is still alive, or more hook stages can run after the first
  suite reports `Passed`.
- You need to edit or add a file in the worktree while a background commit hook
  runs.

## Verified Workflow

### Quick Reference

```bash
# 1. Test whether the commit exists, before any pull request.
git log --oneline origin/main..HEAD

# 2. If empty: inspect the complete hook output for the aborting hook.
git commit -m "<message>" 2>&1 | grep -vE "^check .*Passed$" | head -20

# 3. Apply the formatter yourself, then stage and commit.
<formatter> format <edited files>
git add <edited files> && git commit -m "<message>"
git log --oneline origin/main..HEAD   # required: one commit

# Keep the commit status in the control flow. A pipeline returns the last
# command's status, so do not chain the push after a pipe.
if ! git commit -m "<message>" >"$commit_log" 2>&1; then
  tail -20 "$commit_log"
  exit 1
fi
git log --oneline origin/main..HEAD   # required: one commit before the push
git push -u --no-follow-tags origin <branch>

# A stale base already pushed to the task branch: replace it with a lease.
git ls-remote origin "refs/heads/<branch>"
git push --force-with-lease="refs/heads/<branch>:<remote_oid>" --no-follow-tags origin <branch>

# Background commit: wait for the process before you decide the outcome.
wait "$commit_pid"
git log --oneline origin/main..HEAD   # required: one commit

# After a rollback abort: confirm that the staged snapshot survived.
git diff --stat                       # expected: no unstaged output
git diff --cached --stat              # expected: the intended staged snapshot
```

### Suggested Approach

1. Treat `git log --oneline <base>..HEAD` as the completion check for a commit.
   A push is not the proof that a commit exists.
2. Read the complete hook output. A hook framework buffers output and can place
   a failure above later passing hooks, so a tail view hides it. Filter passing
   hooks instead of truncating the stream. When you pipe the commit output for
   reading, keep the pipeline out of the control flow: a pipeline returns the
   last command's status, so a later `&&` step runs after a failed commit.
   Capture the output to a file, test the commit command itself, then read the
   file.
3. Recognize the rollback signature: `[WARNING] Stashed changes conflicted
   with hook auto-fixes... Rolling back fixes...`. This proves that the commit
   aborted even when the tree shows no change.
4. Recognize the other abort branch: a rejecting gate. A type checker, linter,
   or test hook aborts the commit by reporting a diagnostic; the tree is
   unchanged and there is no rollback warning. Fix the reported diagnostic,
   stage the change, and commit again. Do not repeat the same command.
5. Apply the formatter to the edited files and stage the result before you
   commit. This removes the hook's edit and its stash conflict.
6. Repeat the existence check after the commit and before the push and the
   pull request.
7. If a stale base was already pushed to the task branch before the commit
   existed, repair the remote after the real commit exists: read the remote
   head with `git ls-remote`, confirm it is the stale commit, and replace it
   with a leased force-push bound to that head. Never use a bare force.
8. For a background commit, wait for the process to exit before you decide the
   outcome. `git log` shows the old head while the process is alive between
   hook stages. Use the process identity (`wait "$commit_pid"` or
   `kill -0 "$commit_pid"`), then run the existence check.
9. Do not modify or add files in the worktree while a background commit's hook
   process is alive. The hook framework stashes unstaged changes when the run
   starts; an edit made during the run conflicts at the stash restore
   (`Stashed changes conflicted with hook auto-fixes... Rolling back fixes...`)
   and aborts the run. A test hook also collects the live worktree, so a new
   untracked test file can fail the commit. Prepare and stage all edits before
   the background commit; put drafts outside the worktree or wait for exit.
10. After a rollback abort, confirm that the staged index survived. The
    rollback restores the pre-commit content and usually keeps the staged
    snapshot. Check `git diff --stat` (no unstaged output) and
    `git diff --cached --stat`, stage only the files that the hook reported,
    then run the commit again.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Read the tail of the commit output | Piped the commit through `tail -2` and treated "Passed" as success | The failing hook report was above the last passing hooks, so the abort was invisible | Read the complete output and filter passing lines out |
| Re-commit without changing the tree | Repeated the same command after a pull-request failure | The hook rewrote the file again, so the same abort repeated | Fix the input to the hook instead of repeating the command |
| Trust the push result | Pushed, then created the pull request | The push moved the base commit to the base branch; the pull request had no commits | Check `git log` between base and head before the push and before the pull request |
| Chain the commit into a filter and then the push | `git commit ... 2>&1 \| tail -2 && git push ...` | The pipeline exited with the filter's status 0. The type-check gate had aborted the commit, so the push published the base head and the pull request failed with "No commits between" | Do not chain a state-changing command behind a pipeline. Capture the log, test the commit status, and check `git log <base>..HEAD` before the push |
| Poll `git log` while the background hook process still runs | Saw the old head and concluded that the commit aborted | The process was alive between hook stages, and the commit landed after it exited | Wait for the process to exit, then check `git log` |
| Edit a test file while a background commit hook runs | Fixed a lint diagnostic in the worktree during the run | The stash restore conflicted and the hook framework rolled back the fixes; a test hook also collected the live worktree | Prepare and stage all edits before the background commit; write drafts outside the worktree |

## Results & Parameters

### Configuration

```bash
# Abort signature to search for in the complete commit output.
grep -nE "files were modified by this hook|Rolling back fixes" <commit output>

# Required existence check: one line of output means the commit exists.
git log --oneline <base>..HEAD

# Keep the commit status; test the command, not a filter of its output.
git commit -m "<message>" >"$commit_log" 2>&1 || { tail -20 "$commit_log"; exit 1; }

# Replace a mistakenly pushed base head with a lease after the real commit exists.
git push --force-with-lease="refs/heads/<branch>:<remote_oid>" --no-follow-tags origin <branch>

# Decide a background commit outcome only after the process exits.
wait "$commit_pid"
git log --oneline <base>..HEAD

# Confirm that the staged snapshot survived a rollback abort.
git diff --stat          # expected: empty
git diff --cached --stat # expected: the intended staged snapshot
```

### Expected Output

- The failure signature appears before the re-staging step and is absent after it.
- `git log --oneline <base>..HEAD` prints the new commit.
- Pull-request creation succeeds.
- After a mistaken base push, the task branch points at the new commit and the pull request opens against it.
- Safety bound: apply the formatter to the files that this change edits. Do not
  reformat unrelated files only to make the hook pass.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An automation repository with a formatter hook in a pre-commit suite | Three consecutive commit attempts across one session | See [notes](./verify-commit-landed-before-opening-pr.notes.md). |
| A service repository with a type-check commit gate | The commit was piped into `tail` and chained to the push; the gate rejected a test annotation type | The push published the base head; the fix committed the corrected code and replaced the remote head with a leased force-push. See notes. |
| An automation repository with a long pre-commit suite run in the background | The background commit process was alive in a later hook stage, and a worktree edit during the run caused the stash-conflict rollback | Waited for the process, confirmed `git log` and the intact staged snapshot, then re-staged and committed. See notes. |

## References

- [Related skill: formatter edits to pre-existing files](./ruff-format-preexisting-files-precommit.md)
- [Related skill: complete hook output instead of a tail slice](./worktree-phantom-dirs-block-validated-commit.md)