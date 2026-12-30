# Notes: verify-commit-landed-before-opening-pr

Supporting evidence for
[verify-commit-landed-before-opening-pr.md](./verify-commit-landed-before-opening-pr.md).
This file is outside normal retrieval. The main skill holds the rules that the
workflow requires.

## Incident shape

Three commits in one session aborted without a visible error. Each time the
next step was a branch push followed by a pull-request create, which failed with
"No commits between \<base\> and \<head\>".

The repeated pattern was:

1. A source edit added a line longer than the configured formatter line length.
2. The commit command ran the pre-commit suite.
3. The formatter hook reported `Failed` with `files were modified by this hook`.
4. An unstaged change in the same tree triggered the stash warning:
   `[WARNING] Stashed changes conflicted with hook auto-fixes... Rolling back fixes...`
5. The hook framework restored the tree. No commit was created.
6. The later `tail` slice of the output showed only passing hooks.

## Observed abort output

```
[WARNING] Unstaged files detected.
[INFO] Stashing unstaged files to <cache path>.
ruff format..............................................................Failed
- hook id: ruff-format
- files were modified by this hook
1 file reformatted, 1 file left unchanged
[WARNING] Stashed changes conflicted with hook auto-fixes... Rolling back fixes...
```

A `tail -2` view of the same run shows the preceding hook lines and no error.

## Why the tree looked clean afterwards

The rollback restores the pre-commit content. `git status` then shows only the
staged changes that the author intended, so no working-tree evidence of the
abort remains. Only the commit graph shows it.

## Fix that worked

Format the edited files explicitly, stage them, and commit again:

```bash
<formatter> format <edited source files> <edited test files>
git add <edited source files> <edited test files>
git commit -m "<message>"
git log --oneline origin/main..HEAD
```

The hook then has nothing to change and the commit lands on the first run.

## Cost of not making the check

Each miss produced an extra push (creating or moving a remote branch that
pointed at the base commit), one failed pull-request create, and one re-commit.
In one case the commit was retried three times before the cause was read from
the complete output.

## Generalization decisions

- The skill states the command shape, not a fixed branch name or tool name, so
  it applies to any base reference and any formatter hook.
- The abort signature is quoted because it is the only evidence that survives
  the rollback. Match it by text.
- The safety bound forbids reformatting unrelated files. This prevents the
  cheaper but wider repair from becoming the habit and keeps the change reviewable.

## Verification limits

- Evidence comes from one repository and one hook suite.
- The exact hook names and formatter are generalized. The decision rule does
  not depend on them.
- No CI evidence was collected for the related skills. The commit-graph check
  is local and deterministic.

## Second incident: rejecting gate behind a piped commit

A later session hit the same "No commits between \<base\> and \<head\>"
error from a different abort cause.

- The command was `git add -A && git commit -S -s -m "<message>" 2>&1 | tail -2 && git push ...`.
- The pre-commit type checker rejected one un-narrowed union annotation in a
  test file. The commit aborted; the tree was unchanged and there was no
  formatter rollback.
- The pipeline exit status was `tail`'s 0. The `&&` chain therefore ran the
  push, which created the remote branch at the base commit.
- The tail slice showed the last passing hook line only, so the failure looked
  like success.
- The next pull-request creation failed with "No commits between \<base\> and
  \<head\>" because the branch had no commits above the base.
- Inspection with `git log --oneline -2` and `git status --porcelain` showed the
  base head and the still-modified files.
- Recovery: fix the reported diagnostic and commit again (the commit then
  landed), then replace the remote head with a leased force-push bound to the
  observed remote commit: read the remote head with `git ls-remote`, then
  `git push --force-with-lease=refs/heads/<branch>:<remote_oid> --no-follow-tags`.
  A bare force was not used.

The durable check is unchanged: `git log --oneline <base>..HEAD` before the
push. The addition is to keep the commit's own exit status in the control
flow.

## Third incident: background commit in flight

A long pre-commit suite motivated a backgrounded commit command
(`nohup git commit ... >"<log>" 2>&1 &`). The background process exposed two
separate hazards.

### In-flight commit looked failed

- The commit process stayed alive for several minutes. The log showed the
  pre-commit stage and then a later commit-message hook stage.
- A `git log --oneline -1` check during that window showed the previous head.
  The conclusion "the commit aborted" was wrong: the process had not exited,
  and the commit landed when it did.
- The distinguishing evidence was the process state (`ps` or `kill -0`), not
  the commit graph. The commit graph cannot show an in-flight commit.

### Worktree edit during the hook run caused the rollback abort

- While an earlier background commit's pre-commit process was alive, a test
  file was edited in the worktree to fix a lint diagnostic.
- The run ended with the abort signature
  `[WARNING] Stashed changes conflicted with hook auto-fixes... Rolling back fixes...`
  and no commit.
- The hook framework had stashed unstaged changes at the start of the run; the
  edit made the restore conflict, and the framework rolled back its own fixes.
- The staged index survived the rollback: `git diff --stat` showed no unstaged
  output and `git diff --cached --stat` still showed the intended snapshot.
- A test hook in the same suite collects the worktree, not the index. A new
  untracked test file written during the run is therefore visible to the hook
  and can fail the commit even when the staged snapshot is correct.

### Recovery

1. Wait for the background commit process to exit (`wait "$commit_pid"` or a
   `kill -0 "$commit_pid"` poll loop).
2. Run `git log --oneline <base>..HEAD` to decide landed or aborted.
3. After a rollback abort, run `git diff --stat` and `git diff --cached --stat`.
   Stage only the files that the fix changed, then run the commit again.
4. For the next background commit, finish all edits and staging first. Write
   any draft file outside the worktree until the process exits.

### Limits

- Evidence is one repository and one hook suite. The rule generalizes to any
  hook framework that stashes unstaged changes around its run and any test
  hook that reads the working tree.
