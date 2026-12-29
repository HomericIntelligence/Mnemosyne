# Notes: issue-review-red-nightly-tier-adjudication

Privacy-safe supporting evidence from the source session (2026-12).

## Source task

An independent reviewer verified a verification-and-closeout plan for a red-main issue. The
reported defect was a required pull-request test shard that failed after a stale-merge window
changed canonical configuration identity inputs. A merged test-only repair re-pinned the affected
test values, and the plan said that only an authorized issue closure remained.

## Observed evidence

- Base push run: the run bound the review base head SHA exactly, concluded success, and the
  required test shard and combined lint-typecheck-test job passed. Every completed job in the run
  succeeded; the scheduled-only database shards were skipped by path filtering.
- Latest nightly run: the run concluded failure with a failed nightly test job and 32 failed
  scheduled-only database shards plus the aggregate database job. Every failing test module in
  the nightly job was listed only in the nightly tier of the test-tier inventory. The nightly
  head SHA was an ancestor of the review base.
- Failure-class comparison: the latest nightly and the pre-window nightly shared the same
  environment-sensitive signature (permission, runtime-identity, and lifecycle classes). One
  class moved from zero occurrences in the pre-window nightly to five setup errors in the
  post-repair nightly: a configuration validator rejected a registered value. Local
  re-execution of that module at the base reproduced five errors in 15.4 s with the same
  validator message. The pre-window nightly had 34 failed jobs, mostly the scheduled-only
  database shards, and no such validator error.
- Plan claims re-derived at the base: the forge pull-request record bound the merge commit and
  the reviewed head; the repair commit was an ancestor of the base; its diff was one test file
  with 20 value swaps; the log range from the repair to the base on the three identity files was
  empty; the cited fence test node passed 10 of 10 locally (31.1 s) and the full module passed
  280 of 280 (218.7 s).
- Disposition: verdict stayed GO with zero findings. The new out-of-tier failure class went into
  the visible review residual-risk section with the tier classification and reproduction
  evidence. No follow-up issue was created because the review boundary permits no other forge
  writes.

## Verification limits

- Local runs used a disposable detached worktree at the base with a scratch-directory override
  on a host whose default temporary filesystem lacks extended-attribute support.
- The nightly gate state at the base itself was not observed; the review base was newer than the
  latest scheduled run.
