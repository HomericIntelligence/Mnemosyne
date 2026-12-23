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
