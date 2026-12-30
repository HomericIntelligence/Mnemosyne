# stale-checkout-redundancy-check — supporting notes

These notes hold the evidence for
[`stale-checkout-redundancy-check.md`](./stale-checkout-redundancy-check.md). They are
not part of normal retrieval.

## Source sequence

1. A long-lived checkout on the default branch held uncommitted changes in three
   files: two client-side checks and one test. The changes relaxed a digest
   refusal into a drift log, following a durable design rule.
2. The local default branch was 353 commits behind the remote. The same behavior
   had already landed on the remote through a different pull request, merged
   hours earlier, with a different structure: a dedicated drift module instead
   of an inline warning.
3. The change's own earlier pull request existed on a named branch and was
   closed as redundant. The owner's closing comment recorded that a rebase
   against current main "leaves no source change".
4. Verification against the remote default branch confirmed equivalence: the
   drift-recording symbol was present on the remote branch, the fixed-identity
   split and the regression test names were present, and the test-file change
   was an older variant of a fixture the remote branch already built.
5. Disposal: the owner approved discarding the overlay. The three files were
   restored, the checkout was fast-forwarded to the remote tip, and runtime
   residue was removed.
6. Branch cleanup followed the repository rules: the worktree head was matched
   against the head recorded in the closed pull request review, the worktree
   was inspected for unique work, and only then was it removed together with
   the local branch. The remote branch was already gone; the stale tracking
   ref was pruned.

## Why the stale checkout misled

| Signal | What it actually proved |
| --- | --- |
| Local default branch without the fix | Only that the local checkout lagged. The remote could already carry the behavior. |
| Overlay diff versus current main | A large difference. Different structure does not mean different behavior. |
| A fresh-looking working tree | Nothing about redundancy. Uncommitted work can duplicate landed work silently. |

## Decision points

- The redundancy verdict came from three independent sources: the marker grep on
  the remote branch, the closed pull request state, and the owner's closing
  comment. One source alone was not treated as proof.
- The discard needed owner approval because it destroyed uncommitted work. The
  update was a plain `--ff-only` merge; no rebase or history rewrite was needed.
- The landed fix and the overlay differed in shape: the landed fix used a shared
  drift module and a request-time identity split, while the overlay used an
  inline warning. A line-level comparison would have called them different; the
  behavior markers called them equivalent.

## Case: a reopened pull request after the base moved

A withdrawal left a revert pull request closed. Hours later the same pull request
was reopened without a fetch. The default branch had moved 25 commits past the
branch base, and a different pull request had already merged the identical revert.

The forge reported the reopened pull request as CONFLICTING. A fetch showed:

- the default branch contained an equivalent revert commit;
- for the two files the pull request changed,
  `git diff --stat origin/<default> HEAD -- <files>` was empty;
- the branch base was 25 commits behind the default branch.

A rebase of that branch would have replayed an empty patch. A force-push based on
the old base could have removed the 25 commits that landed after the branch base.
The pull request was closed again as redundant and no push occurred.

Decision points:

- The conflict was not a rebase task. It was evidence that the default branch
  had moved.
- The empty diff for the changed files was the redundancy proof. The full branch
  diff against the moved default branch was large because it also showed the 25
  commits that the branch lacked.
