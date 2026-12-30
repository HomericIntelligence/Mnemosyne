# Notes: local-failure-set-baseline-diff

Supporting evidence for the main entry. One session, one repository pair, one host.

## Session measurements

| Run | Revision | failed | passed | errors |
| --- | --- | --- | --- | --- |
| Head | change head (single commit on the base) | 149 | 1078 | 242 |
| Base | base revision, scratch worktree, own synced environment | 153 | 1069 | 246 |

Both runs used the same four test files, the same pytest flags (`-q --tb=no -rf`), and the same
Python version. The base worktree got its own environment because the base run must measure the
base tree, not the change tree.

## Delta classification

New failures (head only), two total:

1. An inverted test that asserts a retired header is passed through to the serving engine. It
   failed with a permission error from a credential-cache snapshot permission check before any
   assertion ran. The same production code passed in CI. Classification: environment, known host
   signature.
2. A process-lifecycle test that asserts a child process terminates on reload. It failed in both
   concurrent runs and passed in a solo rerun in 3.9 s. Classification: flake under contention.

Resolved failures (base only), six total: one replaced header-sanitization test plus five
timing or end-to-end flakes in the reverse direction. Each mapped to an intended test change or
to run contention.

## Host conditions

- macOS development host. The suite cannot go green locally because of platform limits:
  filesystem semantics, fixture permission checks, and host records.
- The two pytest sessions overlapped in time. This produced the false new failure in item 2
  above. Sequential runs, or a solo rerun of each suspect, remove this class of error.

## Case: a red base revision is not a baseline

A regression commit landed on the default branch and became the base revision for a repair
branch. The last-green revision was its parent. Every tree ran with the same interpreter,
TMPDIR, and umask.

Base comparison over the 63 modules that import the changed helper:

| Tree | Failing nodes |
| --- | --- |
| Broken base revision | 505 |
| Repair head | 200 |

Repair head against the broken base revision: 0 regressions, 305 resolved. That is the only
delta a base diff can show.

Last-green comparison over the 13 modules that still failed at the repair head:

| Tree | Failing nodes |
| --- | --- |
| Last-green revision | 44 |
| Repair head | 200 |

157 nodes passed at the last-green revision and failed at the repair. Those nodes were already
red at the broken base revision, so the base diff could not see them. The node-set diff, not
the count, produced the verdict: the repair was withdrawn.

## Boundary

This entry covers local pre-push triage only. For CI-side diagnosis see
ci-failure-triage-and-diagnosis and ci-transient-flake-and-environment-failures. For environment
correctness see borrowed-python-env-runs-wrong-worktree.
