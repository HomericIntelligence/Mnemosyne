# Ephemeral Per-Launch Worktree Lifecycle — Supporting Notes

These notes hold supporting evidence for the main skill. They do not carry required rules.

## Scope captured

An automation loop replaced its single permanent per-repository intake worktree with one
ephemeral worktree per launch. The captured work covered:

- the per-launch directory layout and the durable registration;
- the schema version 3 launch receipt and its launch-extended ownership key;
- the nonblocking exclusive owner lock and its instance-scoped reentrancy;
- create-only preparation with a recovery sweep and post-add rollback;
- terminal cleanup in the coordinator's outermost `finally`;
- the legacy permanent intake removal proof;
- the operator runbook and the architecture record.

## Verification evidence

All commands ran locally with a strict markers option and without the default addopts.

- Focused intake unit suite: 92 passed. It included real-Git fixtures, a concurrent-launch
  test, a cross-process lock-timeout test, and a real-subprocess SIGKILL sweep test.
- Worker-base authority suites: 27 passed. They covered the post-cleanup registration-only
  answer and a foreign active launch root.
- Coordinator shutdown suite: 32 passed. Eight tests drove success, fatal, one-SIGTERM,
  two-SIGTERM, and auxiliary-active paths. They proved the terminal order
  `pool shutdown -> finalize -> summary -> cleanup` and one cleanup call per run. They also
  proved that a preserved cleanup failure does not change the exit code.
- Full worker-pool suite: 1075 passed, 5 skipped.
- Full coordinator suite: 163 passed.
- Static checks: lint, format, and type checks on the changed source paths were clean.

The verification level is `verified-local`. The change was under review and had not merged
when this evidence was captured.

## Lock-file creation race on a distributed mount

On a distributed filesystem mount, two concurrent `O_CREAT` opens of the same new lock path
can produce two different inodes. Each process then holds an exclusive `flock` on its own
inode, so both acquisitions succeed. The contention test passes its overlap assertion without
any real contention.

Mitigations that worked in the tests:

1. Create the lock file once before starting the contending threads.
2. Use a bounded hold/retry loop for a duplicate-identity contention test so one thread holds
   the lock while the other attempts it.

The lock semantics stay correct on a local filesystem. The mitigation only makes the test
contention deterministic on the distributed mount.

## Reentrancy state and duplicate-owner contention

The worker pool holds the owner context across the whole run on its retained manager
instance. The manager's `prepare()` enters the owner lock again on the same instance.

- Store the reentrancy flag on the manager instance.
- Do not store it in a ContextVar. A copied context makes a different manager instance see
  the flag as set and skip the real nonblocking acquisition. Duplicate-launch contention then
  passes silently instead of failing closed.

## Sweep proof order

For one candidate directory below `launches/*`, the sweep runs these steps in order:

1. Skip the entry when it is a symlink, not a directory, or has an invalid name.
2. Skip the current launch's own directory.
3. Try a nonblocking exclusive lock on the candidate's `owner.lock`. Any lock error means a
   live owner; skip the entry.
4. Read the launch receipt. An unreadable receipt preserves the entry. A missing receipt with
   an existing worktree preserves the entry. A missing receipt without a worktree removes the
   empty directory.
5. Require the receipt ownership fields to match the candidate path, the common directory, and
   the launch-extended ownership key.
6. For a registered worktree, run these checks. Reject a branch-backed record. Validate the
   pointer and Git configuration. Require no registered descendants. Require a clean detached
   checkout at the receipt revision. Then remove the worktree.
7. Reject an existing worktree with no registration.
8. Remove the launch tree with a lexical no-symlink traversal.

A failed proof warns with the retained path and leaves the entry untouched.

## Retained-path message contract

- A rollback failure re-raises the original error with the retained launch-tree path in the
  message.
- A cleanup failure logs a warning with the retained path, the error summary, and the runbook
  name, and records one structured event.
- The computed exit code is identical with and without a preserved failure.

## Stale tests after create-only preparation

Two worker-pool tests exercised the old reuse path:

- an unavailable run lock surfaced at the worker entry;
- re-preparing with an ambiguous Git ancestry failed closed.

After the switch to create-only preparation, the second prepare in the same launch returns
the retained receipt without running either validation. The ancestry test was deleted with
its unused local-factory switch. The lock-unavailable test kept its behavior under the renamed
launch-lock message.

## Plan filter matching

Four plan verification filters initially selected zero tests:

- `-k "intake_cleanup"` did not match test names that used `launch_intakes_once`;
- `-k "cleanup_preserves_dirty"` did not match `cleanup_preserves_a_dirty_launch_intake`;
- the lock test expected the old `run locking` message text.

Renaming the tests and updating the expected message made every filter select its intended
tests. Check `pytest --collect-only -q -k "<filter>"` for each plan filter before treating the
verification as complete.
