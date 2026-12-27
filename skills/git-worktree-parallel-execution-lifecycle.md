---
name: git-worktree-parallel-execution-lifecycle
description: "Use when parallel agents need isolated Git state; one issue is split across disjoint owners; worktree creation races across processes; branch ownership, stale, locked, dirty, ignored-only, merged-tip mismatch, mid-merge or mid-rebase, submodule, staged-snapshot, detached, nested-repository, or foreign-repository worktrees must be classified; hundreds of stale worktrees need a bulk audit and removal; or cleanup is constrained by preservation and destructive-action policy; or a worktree-creation helper fails on an unsupported Git version."
category: tooling
date: 2026-08-06
version: "2.10.0"
license: BSD-3-Clause
verification: unverified
user-invocable: false
tags: [worktree, git, parallel-agents, wave-execution, cleanup, branch-collision, contamination,
  locked-worktree, staged-files, ignored-files, rebase-merge, myrmidon, safety-net, lifecycle,
  submodule,
  squash-merge, patch-id, hand-to-user, first-writer-wins, branch-ownership, superseded, porcelain,
  nul-delimited, path-safety, bulk-cleanup, dry-run, archive, creation-helper-fallback,
  mid-merge, mid-rebase, gitdir-state, nested-worktrees]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/git-worktree-parallel-execution-lifecycle.history"
history-cleanup-date: "2026-09-20"
---

# Git Worktree Parallel Execution Lifecycle

## Overview

Use one explicit worktree per concurrent writer. A worktree isolates `HEAD` and the index, not
repository-wide refs or remote branch names, so allocation and publication still need ownership
checks. Cleanup is a classification problem: prove repository identity, branch/PR state,
cleanliness, and recoverability before removing anything.

This skill remains `unverified`; it consolidates observed procedures and proposed parser/locking
contracts. Do not treat proposed helpers as shipped APIs without checking the target repository.

Supporting cases and provenance are in
[`git-worktree-parallel-execution-lifecycle.notes.md`](git-worktree-parallel-execution-lifecycle.notes.md).
The complete superseded source is in
[`git-worktree-parallel-execution-lifecycle.history`](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/git-worktree-parallel-execution-lifecycle.history).

## When to Use

- Two or more agents or subprocesses can write in the same repository.
- One issue can be split only after assigning disjoint file ownership and dependencies.
- A branch is already checked out, a remote branch name may collide, or two requests resolve to
  the same writable head.
- A worktree is locked, dirty, missing from `git worktree list`, contains submodules, or appears
  stale after a squash/rebase merge.
- A worktree holds an in-progress merge or rebase that cleanup must preserve or hand off.
- Worktree creation races even though an in-process `threading.Lock` exists.
- A detached worktree or a local-only branch has no matching PR by branch name.
- A worktree has staged-only changes that may restore an older commit rather than introduce new work.
- A worktree has ignored files that may hold unique local artifacts, or removal would delete them.
- A merged-PR worktree tip differs from the recorded PR head or stays ahead of the default branch.
- Cleanup would require discarding uncommitted work, force-removing a worktree, or deleting a
  branch.
- A write or directory create fails with "No space left on device" while `df` reports ample free
  space, and the worktree root holds hundreds of worktrees.
- Hundreds of worktrees accumulated and only a few dozen have an open pull request.
- Old release trees or evidence directories must be retired by age.
- A cleanup deletes a scratch tree that contains nested repositories or worktrees whose common Git
  directory is inside it.
- A worktree-creation helper or driver fails at preparation because the installed Git rejects
  `git worktree list --porcelain -z`.

## Verified Workflow

### 1. Establish the isolation and ownership boundary

Fetch before resolving the base, confirm the actual repository root and remote, and reserve unique
branch and path names.

```bash
git fetch origin
git rev-parse --show-toplevel
git remote get-url origin
git ls-remote --exit-code --heads origin <branch>
git worktree list --porcelain -z
```

Create from an immutable or freshly fetched base. Use the worktree directory as the working
directory for every edit and Git command.

```bash
git worktree add -b <unique-branch> <absolute-worktree-path> origin/main
git -C <absolute-worktree-path> status --short --branch
```

Before every commit, assert the branch and ownership scope:

```bash
test "$(git branch --show-current)" = "<unique-branch>"
git status --short
git diff --name-only --cached
```

If several logical items resolve to the same branch, admit exactly one writer. Reuse is safe only
for the requesting item's expected path. Treat later writers as permanently superseded; retrying
cannot create ownership.

### 1A. Creation helper failure on an old Git version

A creation helper (or a driver that wraps one) can fail at preparation before it creates anything.
The signature is a hard preflight error, not a race: the helper calls
`git worktree list --porcelain -z` to resolve the primary project root, and the installed Git
rejects the switch:

```text
error: unknown switch `z'
```

`git worktree list --porcelain -z` needs a Git with `-z` support for the list command (Git 2.36 or
newer). An older build, such as Git 2.34.x, aborts the helper with exit 128 before the worktree is
created. The failure happens at the start of preparation, not during the `git worktree add` call.

Use a native fallback. Do not hand-edit the helper to drop or fake the `-z` call: the helper is a
trusted tool, and the fallback must be a presentation of the same checks, not a workaround of the
guard. Record the evidence in the delivery report:

```bash
git --version                                     # e.g. git version 2.34.1
<helper> --dry-run ...                             # capture the exact failed command
```

Then rerun the preparation as plain commands with the checks the helper performs:

```bash
git fetch origin                                   # exact base SHA (e.g. origin/main)
git ls-remote --exit-code --heads origin <branch>  # branch must be absent locally and remotely
git branch --list <branch>                          # no local branch yet
git worktree list                                  # path must be absent
git worktree add -b <unique-branch> <absolute-path> <exact-base-SHA>
git -C <absolute-path> rev-parse HEAD              # must equal the recorded base SHA
```

Confirm the destination is inside the same primary project and that the `.worktrees/` ignore rule
is present, and verify the worktree HEAD equals the exact base SHA before every commit. Use
`git -C <path>` (or a `cd` chained with `&&`) instead of bare `cd`, and report the broken helper
honestly: the delivery report states that the helper was not used and why (the exact failure
signature, the Git version, and the fallback commands run), instead of claiming helper success.

### 2. Split work by dependencies and hot files

Map every task to owned paths before dispatch. Run independent owners concurrently, but serialize
tasks that touch the same main/history/index file or depend on a preceding merge. Give every worker
the worktree path, branch, base, owned files, forbidden files, validations, and publication rules.

Do not rely on disjoint files in a shared checkout: branch switches, stash, rebase metadata, and
the shared index can still move another writer's work. Harness-created clones may also hide sibling
branches, so use explicit linked worktrees when cross-branch inspection matters.

### 3. Serialize cross-process allocation

First determine whether contention is among threads or processes. `threading.Lock` protects only
one interpreter. For subprocesses sharing Git metadata and filesystem paths, hold one
repository-scoped advisory file lock across all of these operations:

1. Refresh and parse the worktree inventory.
2. Detect the current branch holder.
3. Decide same-path reuse versus typed ownership rejection.
4. Run `git worktree add`.

The existence check and add must be inside the same lock; otherwise they form a TOCTOU race. Prefer
one reusable `file_lock(path, blocking=True)` context manager over duplicated inline `fcntl.flock`
blocks. A nonblocking acquisition should raise a typed "lock unavailable" outcome, not silently
continue.

### 4. Parse inventory without losing paths

Request `git worktree list --porcelain -z` and parse NUL-delimited attributes into stateful records.
Keep each complete path paired with its branch, HEAD, and `locked` attribute. Never use
`awk '{print $2}'`, shell word splitting, or newline-only records: paths and lock reasons can contain
spaces or newlines.

Before touching a worktree-looking directory, verify both:

```bash
git -C <candidate> remote get-url origin
git worktree list --porcelain -z
```

A directory whose remote differs, or which is absent from the current repository's worktree
inventory, is out of scope even if it lives beneath a familiar build directory.

### 5. Classify before cleanup

For each candidate, record branch, PR state, dirtiness, lock state, submodule presence, and unique
work. Use PR state as the merge authority in squash/rebase repositories; `git branch --merged`,
ahead counts, and `git cherry` can report old commits as unique after their patch shipped under a
new SHA.

```bash
git -C <worktree> status --porcelain
git -C <worktree> status --porcelain --ignored
gh pr list --head <branch> --state all --json number,state,url
git cherry origin/main <branch>
git diff --name-status origin/main...<branch>
```

For CLOSED plus `cherry=+`, investigate whether the content landed through another PR and whether
the touched paths still exist on main. For apparent deleted-file drift:

```bash
git cat-file -e origin/main:<path>
```

When branch-name lookup returns no PR, including for a detached HEAD or a branch with a renamed
head, ask which PRs contain the commit:

```bash
gh api repos/<owner>/<repo>/commits/<sha>/pulls
```

Use `merged_at` to separate a merged-PR snapshot from a closed-unmerged PR: the endpoint reports
`state=closed` for both. An empty result or 404 does not prove unique work; inspect the content and
keep the worktree. A commit that belongs to a merged PR is evidence of a stale snapshot, not proof
that removal is safe.

A local tip can differ from a merged PR head and hold only landed work when a follow-up PR merged
the extra commits under different SHAs. Compare each commit ahead of the default branch by stable
patch identifier with upstream commits on the same paths:

```bash
for c in $(git rev-list origin/main..HEAD); do git show "$c" | git patch-id --stable; done
```

If every local commit matches an upstream commit, record the matches, archive the tip
(`git update-ref refs/archive/<name> HEAD`), and remove the clean worktree. If one has no match,
preserve the worktree; ahead count or `git cherry` `+` alone does not prove unique work.

For staged-only changes, compare the index with history before treating the diff as new work. An
index that matches an older commit, or blobs that occur in older commits, is a reverted snapshot:

```bash
git diff-index --cached --quiet <commit>
git rev-parse :<path>
git log --all --oneline --find-object=<blob> -- <path>
```

If every staged path matches an older committed state, do not archive or commit it as novel work.
If any path has no history match, treat it as unique until content review proves otherwise.

Success means the path exists on main and the checkout may merely be stale. Inspect untracked
files; do not assume a large dirty count is cache noise. If unstaged edits vanished after a foreign
branch switch, inspect `git stash list` for `WIP on <branch>` and apply the matching stash only in a
fresh owned worktree.

Plain `status --porcelain` omits ignored files, but `git worktree remove <path>` without `--force`
deletes them. Run `git status --porcelain --ignored` before removal. If it reports ignored paths,
decide whether each path is regenerable or unique. Preserve the worktree when any ignored path can
hold unique artifacts.

When a host auto-deletes the source branch on merge (`delete_branch_on_merge`), the PR's own
recorded merge head (`headRefOid`) can already be unreachable in the local object store by the time
cleanup runs, even though the merge itself is real and recent:

```bash
git cat-file -e <headRefOid>   # MISSING is possible for a genuinely merged, deleted branch
```

Do not substitute the squash/rebase merge commit as a content proxy by diffing it directly against
the worktree's `HEAD` (`git diff <mergeCommit> <HEAD>`). That diff also carries every unrelated
change `main` picked up between the PR's merge-base and the merge commit, so it reports differences
for files the candidate branch never touched and gives no reliable verdict either way. When the
recorded merge head cannot be fetched or resolved locally, treat the mismatch as unverifiable
content equivalence, not as proof of divergence: preserve the worktree and report the exact
mismatch (candidate path, branch, PR number, the missing `headRefOid`) instead of deleting it or
inventing an alternate equivalence check.

### 6. Apply the least-destructive cleanup action

- Clean, unlocked, and no unique ignored files: move outside the target, then
  `git worktree remove <path>`. Plain removal deletes ignored files. Run
  `git status --porcelain --ignored` and preserve the worktree when ignored content is not proven
  regenerable.
- Clean and locked: `git worktree unlock <path>`, then remove normally.
- Dirty or uncertain: preserve and ask for a disposition; never auto-commit or auto-discard.
- Foreign repository: leave untouched.
- Initialized submodules: plain removal may fail even after `git submodule deinit`; report that
  force removal is required.
- After successful removals: `git worktree prune`.

Never let a failed `gh` query default to deletion. Capture it explicitly and stop cleanup on error.
Never remove the current working directory; `cd` to the main repository first and use `git -C` for
checks. `git worktree remove` can delete the directory while the calling shell still points into it.
The shell then fails every command with "Working directory does not exist" until you move the
session to an existing directory. An agent host keeps its own working directory separate from the
shell, so moving the session invalidates no committed work. Staged additions survive
`git checkout -- .`; this is one reason discard must be treated as an explicit destructive
operation rather than a casual cleanup step.

If policy blocks `reset --hard`, `clean -fd`, `worktree remove --force`, `rm -rf`, or `branch -D`,
do not work around the guard. Present exact, fully resolved commands and evidence to the user.

#### Capacity failure caused by accumulated worktrees

Use this branch when a write fails with a no-space error but `df -h` shows ample free bytes.

1. Check `df -i` and probe with a small `mkdir` plus `rmdir` in the worktree root. A failed probe
   with free bytes and free inodes points to a per-user, per-directory, or entry-count limit. Name
   the limit as unconfirmed until a quota query proves it.
2. Run the classified cleanup of step 6. Remove only clean worktrees whose work has landed. Keep
   dirty worktrees. Do not hand-delete release or evidence directories to gain space.
3. Removal on a network filesystem is slow. A foreground run can reach the command time limit
   after a small share of the work. Each removal is independent, so a partial result is safe.
   Probe the write again. Then run the remainder in the background with output in a log file.
4. Before any retry, list the worktrees again. Do not repeat a removal from an old list.
5. Check that unrelated running services were not affected before you report the repair.

#### Bulk cleanup of hundreds of stale worktrees

Use this branch when hundreds of worktrees accumulated and only a few dozen have an open pull
request. Do an audit first. Remove nothing until a dry-run list exists.

1. Audit read-only with a script, not by hand. Make one `gh pr list --state all --limit <N> --json
   headRefName,state,number` call. Then, for each worktree, record the branch, the dirty-file
   count, the ignored-path classes, and the PR states. Put each worktree in one class: open PR
   (keep), merged, closed, no PR, or detached HEAD. Also record `MERGE_HEAD`, `REBASE_HEAD`,
   `rebase-merge/`, and `rebase-apply/` in each per-worktree Git directory. Print the dry-run list before any removal. Run long removals
   in the background. A bulk tidy tool can exceed a foreground time limit on hundreds of worktrees.
   A stale-worktree mode can need Git 2.36 or newer. Check `git --version` first. If it is older,
   use your own script. An old Git can also reject `git worktree list --porcelain -z`. Sort removal
   candidates deepest path first when registered worktrees are nested, so child worktrees are
   removed before a discarded parent.
2. Removal of a linked worktree keeps its branch ref only when the shared Git directory stays
   outside the deletion set. Resolve the common directory for each worktree, including worktrees
   outside the deletion set whose `.git` file points into it:
   `git -C <worktree> rev-parse --git-common-dir`. A nested repository that is deleted takes its
   refs and objects with it, including branches of other worktrees. Preserve each commit that must
   survive in a persistent repository before deletion:
   `git -C <persistent-repo> fetch --no-tags <common-dir> <sha>:refs/archive/<name>`, then confirm
   the commit exists there with `git -C <persistent-repo> cat-file -e <sha>`. Keep the common Git
   directory when a retained dirty worktree depends on it; an independent clone has its Git
   directory inside the removed tree. When the shared Git directory survives, removal of a
   worktree does not delete its branch. Four items are at risk: uncommitted content, a detached
   HEAD that no remote branch contains, in-progress merge or rebase state in the per-worktree Git
   directory, and commits or refs stored in a deleted common Git directory. For a detached HEAD
   whose common directory survives, write a hidden ref before removal:
   `git update-ref refs/archive/<name> <sha>`.
3. In-progress state needs separate preservation. A merge writes `MERGE_HEAD`; a rebase writes
   `rebase-merge/` or `rebase-apply/` with the todo, original head, and message. These files are not
   in the branch or an ordinary diff. Before an authorized removal, archive that per-worktree
   Git-directory state together with staged, unstaged, and untracked content. Do not resolve or
   abort another actor's operation; preserve it for handoff. If a stale rebase is held open by a
   commit-message editor or commit process, identify only PIDs whose command names that worktree's
   Git directory, archive first, terminate those PIDs, then abort or hand off the operation.
4. Archive the diff of a dirty worktree only if its content is not on trunk. For each changed or
   untracked file, compare `git hash-object <file>` with `git rev-parse origin/main:<path>`.
   Ignore cache and build files (`__pycache__`, `.venv`, `node_modules`, `*.pyc`, `*.log`) only when
   they are proven regenerable. Classify `git status --porcelain --ignored` paths before removal
   because plain removal deletes ignored files. If every file matches trunk and no unique ignored
   file exists, remove the worktree and keep no archive. If some files differ, save
   `git diff HEAD`, `git diff --cached --binary`, the small untracked files (set size caps), and
   any state from step 3 to an archive directory. Then remove the worktree. Limit: an equality
   check misses a squash-merged change that differs a little, so some stale archives remain.
   Offer a follow-up prune of the archives.
5. Guards. Skip each of these:
   - a worktree with recent Git activity (`HEAD` or index mtime within about 2 hours);
   - a locked worktree (do not unlock it without the owner's decision);
   - a release, stage, or deployed tree, and any tree that a running process uses
     (`pgrep -f <path>`);
   - the main checkout and your own worktree.

   Check that each directory still exists when the loop reaches it, because another tool can remove
   it during the run. Also re-read HEAD and skip a candidate when it differs from the audited
   value; a new commit means new work entered the tree after approval. Do not run
   `pkill -f <script>` from a shell whose own command line contains the pattern. The command kills
   its own shell.
6. Retire old release trees and evidence by version or date against a cutoff. Keep the current
   release and the previous release, and keep anything unclear near the cutoff. List the candidates
   with their sizes and get approval before you delete. Delete in a background script that logs each
   failure. A directory that another user owns with mode 0700 returns "Permission denied" even for
   a listing. Do not use `chmod` or `sudo` to get around it. Give the exact `rm` command to the
   owner, and verify afterward that the directory is empty.

Measured case: see the notes companion.

### 7. Recover contamination or stranded work

When commits leaked between branches, identify each owner's commits and rebuild from the intended
base in a fresh worktree. Prefer cherry-picking known-good commits to complicated revert chains.
Protect any rewritten remote with the exact observed old head:

```bash
git push --force-with-lease=refs/heads/<branch>:<old-head> origin HEAD:<branch>
```

For uncommitted work on a hijacked shared checkout, export a patch or locate the stash, create a
fresh owned worktree, apply there, and revalidate. Never keep editing after `HEAD` or the branch
changes unexpectedly.

An assigned worktree can disappear while its worker still runs, for example when a host removes an
unchanged worktree. A later `cd <path>` then fails. If the next command still runs, it runs in the
current directory, which can be the shared checkout. Check that the path exists before each git
command, or use `git -C <path>` after you verify the path. Join a `cd` and a git command with
`&&`, not `;`. After such a slip, check the shared checkout:

- `git rev-parse HEAD` equals the previous head;
- no `.git/rebase-merge` or `.git/rebase-apply` directory exists;
- `git status --porcelain` shows only the files that were there before; and
- `git stash list` is unchanged.

A `git fetch` only updates remote refs, and an aborted rebase leaves the checkout as it was. Then
create a new owned worktree and redo the work there. To recover the vanished worktree itself, use
`worktree-deleted-mid-session-recovery`.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Multiple writers in one checkout | Multiple writers in one checkout | Shared `HEAD`, index, stash, and rebase state contaminate work | One explicit worktree per writer |
| In-process lock around subprocess allocation | In-process lock around subprocess allocation | Each process owns a different lock | One repository-scoped file lock around check and add |
| Path-exists check before locked add | Path-exists check before locked add | Cross-process TOCTOU race | Recheck inventory inside the lock |
| `git cherry` or `--merged` as merge proof | `git cherry` or `--merged` as merge proof | Squash/rebase changes commit identity | Trust live PR state plus content evidence |
| Word-splitting porcelain output | Word-splitting porcelain output | Corrupts paths and record associations | Parse `--porcelain -z` statefully |
| Blind cleanup under build directories | Blind cleanup under build directories | May target another repository | Verify remote and worktree membership |
| Force cleanup of dirty/submodule worktrees | Force cleanup of dirty/submodule worktrees | Destructive and often policy-blocked | Preserve, classify, and hand off exact commands |
| Foreground cleanup of hundreds of worktrees on a network filesystem | Ran the full cleanup in one command with a time limit | The limit ended the run after a few removals | Probe the write, then run the rest in the background and re-list before a retry |
| Branch reuse for a second logical issue | Branch reuse for a second logical issue | Creates two writers for one head | First writer wins; later item is superseded |
| `cd` into a worktree that a host had removed, then a git command | The `cd` failed and the next command ran in the current directory | A fetch and a rebase ran in the shared checkout | Verify the path or use `git -C`; after a slip check head, rebase directories, status, and stash list |
| Diffing a worktree's `HEAD` against the PR's squash/rebase merge commit as a content-equivalence proxy | Used because the PR's recorded `headRefOid` was already pruned after the host auto-deleted the merged branch | The merge commit also carries every unrelated change `main` picked up since the merge-base, so the diff reports noise regardless of whether the candidate's own content landed | Treat a missing `headRefOid` as unverifiable, not as proof either way; preserve the worktree and report the exact mismatch |
| Patch the creation helper or re-spell the `--porcelain -z` call to sneak past the guard | The helper dies at preparation because the installed Git rejects it | A helper patch is not authority over the target repository; the wrapper records a false success and hides the real failure | Report the failure, the Git version, and the fallback commands in the delivery report; run the native preparation instead |
| Removing mid-merge or mid-rebase worktrees with only a diff archive | Saved the worktree diff and untracked files, then force-removed dirty worktrees that had an operation in progress | Staged conflict resolutions, sequencer todo, original head, and marker files exist only in the per-worktree Git directory | Archive the Git-directory state and staged, unstaged, and untracked content before removal; keep another actor's operation for handoff |
| Removing nested worktrees in inventory order | Iterated over registered paths in listing order | A parent path removal came before registered child worktrees under it | Sort removal candidates deepest path first and remove child worktrees before a discarded parent |
| Treating an absent branch-name PR lookup as unique work | Classified detached and renamed-branch worktrees only by `gh pr list --head <branch>` | The branch lookup missed merged-PR commits and mislabeled many stale snapshots as local-only | Query `commits/<sha>/pulls`; use `merged_at`, not `state`, to distinguish merged from closed-unmerged snapshots; keep 404/empty results for content review |
| Treating a merged-PR tip mismatch as unverifiable | Kept a clean merged worktree because its tip was ahead of the PR head | A follow-up PR landed the extra commits under different SHAs; all local commits matched upstream patch-ids | Match each local-only commit by patch-id; when all match, archive the tip and remove the clean worktree |
| Treating a staged-only revert as new work | Compared the staged tree only with `HEAD` and trunk | The index exactly matched an older commit; the diff was a stale reverted snapshot, not an edit to commit or archive | Compare index blobs or the whole index with older commits before archiving or committing |
| Removing an approved worktree after its HEAD advanced | Reused the audit HEAD during a delayed removal batch | A new commit arrived before the loop reached the path | Re-read HEAD immediately before removal and skip the path when it changed |
| Treating a plain-clean worktree as having nothing to lose | Removed an approved path after plain `status --porcelain` returned no output | Ignored files are omitted from plain status, and `git worktree remove` without `--force` deleted them | Run `git status --porcelain --ignored` and classify ignored paths before removal |
| Removing a scratch tree that contained nested repositories | Deleted the nested repositories with the scratch tree after classifying only the top-level worktrees | Worktree `.git` files pointed into the deleted repositories; branch refs and objects were lost, and retained worktrees outside the tree could no longer run Git commands | Resolve `--git-common-dir` for every worktree, fetch required commits into a persistent repository before deletion, and keep common Git directories used by retained dirty worktrees |

## Results & Parameters

Copy-ready worker contract:

```text
worktree: <absolute path>
branch: <unique branch>
base: <immutable SHA or fetched remote ref>
owned paths: <explicit list>
forbidden paths: <explicit list>
verification: <commands>
publication: <push/PR rules>
```

Safety invariants:

1. A writable branch has at most one active owner.
2. Worktree allocation is atomic across processes.
3. Inventory parsing preserves arbitrary paths.
4. Destructive cleanup requires proven scope and explicit authority.
5. A failed remote query never becomes permission to delete.
6. A deleted tree must not hold the only common Git directory or ref for retained work.

## Verified On

- Source observations through 2026-08-06; bulk in-progress state archival observation added
  2026-12-17; bulk snapshot classification and staged-index comparison added 2026-12-23; nested
  common-directory preservation added 2026-12-23; ignored-file removal probe added 2026-12-23;
  merged-tip patch-equivalence cleanup added 2026-12-26; overall status remains `unverified`.
- Compacted for issue #3335 without upgrading evidence. Detailed cases and proposed helper
  contracts are indexed in the notes companion.
