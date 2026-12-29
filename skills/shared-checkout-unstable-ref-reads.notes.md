# Notes: shared-checkout-unstable-ref-reads

## Multi-ref fetch reproduction (git 2.34.1)

Setup: a scratch remote with `main` and `feature` from one base commit. `main` then
gets `main-fix`; `feature` gets `feature-only`. `feature` does not contain `main-fix`.

```bash
git fetch origin main feature
git rev-parse FETCH_HEAD                              # tip of main
git merge-base --is-ancestor <main-fix> FETCH_HEAD    # exit 0: wrong answer for feature

git fetch origin feature main
git rev-parse FETCH_HEAD                              # tip of feature
git merge-base --is-ancestor <main-fix> FETCH_HEAD    # exit 1: correct
```

The `FETCH_HEAD` file holds one line for each fetched ref. A command that wants one
commit takes the first line.

## Named destinations after a force-push (git 2.34.1)

Fetch `feature` into `refs/tmp/a/head`, rewrite the remote `feature` commit, and fetch
again with the same destination:

```bash
git fetch origin feature:refs/tmp/a/head     # rejected (non-fast-forward); ref keeps the old commit
git fetch origin +feature:refs/tmp/a/head    # exit 0; ref is the new commit
```

The `+` changes only a local ref. It pushes nothing.

## Source names with fetch pruning (git 2.34.1)

With `fetch.prune=true`, run each fetch two times:

```bash
git fetch origin +main:refs/tmp/a/base +feature:refs/tmp/a/head
# second run: exit 0, and both refs/tmp/a refs are deleted

git fetch origin +refs/heads/main:refs/tmp/b/base +refs/heads/feature:refs/tmp/b/head
# second and third runs: exit 0, and both refs stay
```

## Post-rebase audit against a moved trunk ref (2026-10)

Evidence from an anonymized hosted monorepo rebase task in a shared store that
several agent lanes fetch from. The task pinned the trunk tip (`A`) and
rebased a pull request onto it. After the rebase, a peer lane's fetch advanced
the shared `origin/main` to a newer tip (`B`). A residual check ran
`git diff origin/main..HEAD` and reported deletions of lines that the trunk
added in `A..B` (new route decorators, an alias test, and assertion lines) in
files the pull request never touched. The first response was to copy those
files from `origin/main` into the head and to report a replay drop.

The head was still based on `A`. A direct comparison of the pinned base with
the live trunk showed that `origin/main` had moved to `B`. Re-pinning to `B`
and rebasing again produced a head whose diff against `B` held only the pull
request's intended delta; the "missing" lines were present because the new
base carried them.

The durable rule: after a rebase, diff against the pinned rebase base SHA.
When the live trunk differs from the pinned base, re-pin and rebase onto the
live tip. Do not restore lines from the newer trunk into a head that is based
on the older base.
