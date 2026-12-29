# merged-content-verify — supporting notes

These notes hold the evidence for
[`merged-content-verify.md`](./merged-content-verify.md). They are not part of
normal retrieval.

## Source sequence

The source was a documentation task in an internal repository. The sequence:

1. A branch with one documentation commit opened a pull request.
2. The pull request reported `MERGED` quickly. The local branch held one more
   commit that added substantial content to the same file.
3. The completion report described the full change.
4. A later check read the merged file from the base branch and found **zero**
   occurrences of the sections from the second commit.
5. `git merge-base --is-ancestor <second-commit> origin/<base>` returned
   non-zero, which confirmed that the commit was absent from the base.
6. The branch was rebased onto the current base. The rebase reported
   `skipped previously applied commit` for the first commit, because the base
   already contained it. Only the second commit remained.
7. The rebased branch opened a follow-up pull request. The diff against the base
   was the single changed file.

## Why the first signal was misleading

| Signal | What it actually proves |
| --- | --- |
| `state: MERGED` | A pull request merged. It does not name the content. |
| Required check passed | The check ran on some head of that pull request. |
| Merge commit exists | The base history contains a merge. It does not contain your later commit. |
| Commit list shows one commit | The list reflects the pull request head at the time of merge. |

## The check that worked

```bash
git fetch origin <base> --quiet
git merge-base --is-ancestor <commit> origin/<base> \
  && echo "content on base" || echo "content MISSING from base"
git show origin/<base>:<path> | grep -c "<distinctive marker>"
```

The marker test is the stronger check. A commit can be an ancestor of the base
and still fail to contain a specific file change after a later revert,
superseding change, or partial replay.

## Rebase skipped-commit message

The rebase printed:

```
warning: skipped previously applied commit <sha>
hint: use --reapply-cherry-picks to include skipped commits
```

This warning is correct and expected. Do not use `--reapply-cherry-picks` here.
It would replay the commit that the base already contains.

## Follow-up pull request wording

Do not write `Closes #<n>` for a pull request that already merged. The number
is already closed, and the keyword does not add a useful link. State that the
follow-up supersedes the content that the earlier pull request merged without.

## Boundaries

- This lesson does not apply to a pull request that is still open. Use normal
  merge-readiness checks for that state.
- A merge queue changes the timing, not the rule. Verify the base branch
  content.
- A force-push to an already-merged branch cannot create a second merge. Open a
  new branch and a new pull request instead.

## Squash merge after the base branch advanced

A review lane completed a source review at a head that descended from the
review base. The owner squash-merged the pull request after the base branch
had advanced with other changes that touched 4 of the same 7 files. The merge
commit had one parent, the base tip before the merge.

Checks that were run:

1. The reviewed diff (`git diff <review-base> <reviewed-head> --stat`) and the
   merge commit's first-parent diff (`git diff <merge-commit>^1 <merge-commit>
   --stat`) reported the same 7 paths and the same insertion and deletion
   counts (880 insertions, 3 deletions).
2. Per-path blob comparison found that 4 of the 7 blobs at the merge commit
   differed from the reviewed-head blobs. The difference matched the base
   advance between the review base and the merge parent in path set and line
   counts (40 insertions, 8 deletions).
3. `git merge-tree --write-tree <merge-parent> <reviewed-head>` produced the
   exact tree object identifier of the merge commit. The merge tree was
   therefore the three-way merge of the merge parent and the reviewed head:
   the reviewed change set landed together with the base advance, and no other
   content was added.
4. `git merge-base --is-ancestor <reviewed-head> <merge-commit>` exited 1, as
   expected for a squash commit that is not the reviewed head.

Reusable outcome: do not claim byte-identical reviewed content from equal
changed-path and line counts after a squash merge. Reproduce the merge tree
with `git merge-tree --write-tree <merge-parent> <reviewed-head>` and compare
it with the merge commit tree. A different tree names content that a clean
merge of the reviewed head and the merge parent would not produce.

## Squash merge message after a reversing commit

A verifier checked a closed bug after a pull request was squash-merged. The
merged commit message named two changes: a cap on the test-runner version in
the dependency manifest and lock file, and a generic digest-pin check for one
configuration file. The merged tree contained the digest check but not the cap.

The verifier read the squash-merge commit stat, saw that only the test file
changed, and reopened the closed bug with a finding that the cap never landed.

The pull request had two commits. The first added the cap and the digest check.
The second deliberately removed the cap and kept the digest check, because two
other merged changes had repaired the test-runner problems that the cap
protected against. The squash merge recorded the first commit's message over
the final tree.

The diagnosis:

```bash
gh pr view <n> --json commits --jq '.commits[] | "\(.oid[0:8]) \(.messageHeadline)"'
git log -1 <reversing-commit> --format=%B
git show <base>:<manifest> | grep -n "<runner>"
```

The second commit message gave the reason, and the merged tree contained the
two repairs. The affected tests passed under the test-runner version that the
manifest resolves (the local environment had an older version installed). The
record was corrected with that evidence, and the bug stayed closed.

Reusable outcome: a squash-merge message that names a change absent from the
merged tree can come from a later commit that removed the change on purpose.
List the pull request commits and read the last commit's message before you
reopen an issue or re-land a change, then verify the reversal's reason on the
merged tree and with the CI-resolved tool version.

## Privacy review

This note keeps the generalized pattern only. It removes repository paths,
branch names, commit identifiers, pull request numbers, and the internal content
of the documentation change.