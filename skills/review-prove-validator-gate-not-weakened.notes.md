# Notes: Prove a Validation Gate Was Not Weakened

Supporting evidence for
[review-prove-validator-gate-not-weakened](review-prove-validator-gate-not-weakened.md).

## Source case

A pull request repaired four existing architecture records so a rebase-time semantic validator
accepted the whole record directory. The pull request did not change the validator or its
contract test.

The review extracted the record directory from the base commit and from the fetched head commit
into separate clean directories. It then ran the shipped validator against each directory:

- Base commit: the validator returned a failure that named the first malformed record.
- Fetched head commit: the validator returned clean.
- Gate diff: the validator source and the validator contract test had no diff between base and
  head.
- Contract test: 9 passed.

The review also ran the focused validator tests in a detached worktree of the exact head. That
worktree was removed after verification.

## Why the gate diff matters

A validator that is relaxed only in the head commit still fails at the base commit and passes at
the head commit. The base-fail and head-pass pair is necessary, but it is not sufficient to show
that the rule stayed the same. The diff of the validator source, its configuration, and its
contract test closes that gap.

## Generalization map

| Original detail | Generalized form |
| --- | --- |
| Repository with architecture decision records and a rebase-time semantic validator | A repository with a structural or semantic validator over committed records |
| Specific function and test names | The shipped validator and its contract test |
| Specific record directory | The validated directory extracted from each tree |

No repository name, organization name, issue number, person name, or internal path is stored.
