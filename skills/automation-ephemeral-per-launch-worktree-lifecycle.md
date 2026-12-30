---
name: automation-ephemeral-per-launch-worktree-lifecycle
description: "Give each automation launch its own ephemeral intake worktree and recover abandoned ones with a lock-proof sweep. Use when: (1) a fixed per-repository worktree accumulates cross-run coupling, reuse or rebind logic, and generation counters, (2) a crashed or dirty intake blocks every later run, (3) concurrent launches for one repository must each get an isolated intake worktree, or (4) cleanup failures must report the retained path without changing the run exit code."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - automation
  - worktree
  - intake
  - ephemeral
  - per-launch
  - owner-lock
  - advisory-lock
  - recovery-sweep
  - lifecycle
  - terminal-cleanup
  - crash-recovery
  - retained-path
---

# Ephemeral Per-Launch Worktree Lifecycle with a Lock-Proof Recovery Sweep

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Give each automation launch its own disposable intake worktree. Recover abandoned launch trees without PID liveness checks or path rebinding. |
| **Outcome** | Implemented and locally verified for a repository-intake worktree. Launch names are unique and preparation is create-only. A recovery sweep removes abandoned launch trees. Terminal cleanup reports retained paths and never changes the run exit code. |
| **Verification** | verified-local — focused unit and cross-process suites passed, including a real-subprocess SIGKILL sweep test and a coordinator shutdown matrix. The change was under review and had not merged. |

## When to Use

- A long-running automation process keeps one reusable per-repository intake worktree at a fixed
  path. It owns a generation counter, a run lease, or a rebind protocol.
- A crashed or dirty intake blocks every later run until an operator steps in.
- Two concurrent launches for one repository must each get an isolated intake worktree.
- An intake is needed for one launch only. Per-item worktrees that it feeds must stay outside the
  disposable launch tree.
- Cleanup failures must preserve the path and report it. They must never change the run exit
  code.
- A hard process exit or crash must not need operator cleanup.

Do not use this skill for the per-item writer worktrees themselves. Use
[git-worktree-parallel-execution-lifecycle](git-worktree-parallel-execution-lifecycle.md) for
their allocation and preservation rules.

## Verified Workflow

### Quick Reference

```text
layout:
  <state-root>/intake-registration.json     durable; launch-independent ownership key
  <state-root>/launches/<launch-identity>/  disposable launch tree
    worktree/                               detached, pinned to the fetched head
    receipt.json                            schema v3; launch identity; generation 1
    owner.lock                              nonblocking exclusive; proves a live launch

prepare (owner lock outermost, Git metadata lock nested inside):
  1. prove caller and state paths, including the symlink chain
  2. run the abandoned-intake sweep
  3. create-only: fetch -> worktree add --detach -> proofs -> atomic registration and receipt
  4. on failure after add: roll back the launch tree in the same lock scope

cleanup (outermost finally, after both worker lanes stop and the final summary finishes):
  re-prove registered, clean, detached, and no registered descendants
  -> remove the Git worktree and the launch tree
  failure -> warn with the retained path and runbook name; exit code unchanged
```

### Suggested Approach

1. **Give each launch a unique tree and a durable registration.**
   Put each launch's intake at `launches/<launch-identity>/worktree` below the durable state root.
   Use the run identity as the launch identity, so two launches never share a path.
   Keep a small durable `intake-registration.json` at the state root. Record the repository
   identity, digest, state root, and active launch identity in it.
   Give the registration a launch-independent ownership key. Extend that key with the launch
   identity for the per-launch receipt.

2. **Make preparation create-only.**
   Delete the reuse, rebind, and fast-forward branches. A launch prepares its intake once.
   A repeated request in the same launch returns the identical retained receipt.
   Pin the detached checkout to the verified fetched remote head.
   Write the registration and the receipt atomically.

3. **Prove live ownership with one nonblocking exclusive owner lock.**
   Hold `owner.lock` in the launch directory for the whole run.
   A duplicate launch identity fails closed when it cannot acquire the lock.
   Keep the reentrancy flag on the lock owner instance, not in a ContextVar.
   A copied context makes another instance believe it already holds the lock.
   That instance skips the nonblocking acquisition and masks duplicate-owner contention.

4. **Run the abandoned-intake sweep first under the metadata lock.**
   Scan `launches/*` and skip your own directory.
   For each entry, attempt a nonblocking exclusive lock on its `owner.lock`.
   Acquisition proves that no live launch owns the entry: the kernel releases the lock on
   process exit or kill.
   Then require this proof set before removal:

   - The registration and receipt match the tree path.
   - The worktree pointer and configuration are safe.
   - The checkout is clean, detached, and at the receipt revision.
   - No registered descendant worktree exists below it.

   Preserve a held lock or a failed proof with a warning.

5. **Roll back a post-add failure inside the same lock scope.**
   A failure can occur after `worktree add --detach` and before both atomic writes finish.
   Then re-run the proofs, remove the Git worktree, and remove the launch tree with a lexical
   no-symlink traversal.
   If the rollback fails, preserve the tree and re-raise the original error with the retained
   path.
   The next launch's sweep recovers the preserved tree.

6. **Clean up after the consumers stop and the summary finishes.**
   Call terminal intake cleanup in the outermost `finally`. Both worker lanes must stop and join
   first, and the final summary must finish first.
   Each removal re-proves the state before Git removes the worktree.
   Report each preserved failure as a warning with the retained path and the runbook name.
   Record one event for each preserved failure. Never change the computed exit code.

7. **Remove the legacy fixed intake only with the same proof.**
   Remove the legacy permanent intake only when its legacy run lock is acquirable.
   The clean, detached, descendant-free proof must also pass.
   Migrate durable state below its build directory before removal.
   The durable registration must still answer the worker-base path question after launch
   cleanup. Validate the launch receipt only while its tree exists.

8. **Isolate tests from the lock-file creation race.**
   On a distributed filesystem, two concurrent `O_CREAT` opens of a new lock path can produce
   distinct inodes, so both `flock` acquisitions succeed.
   Pre-create the lock file before starting contending threads.
   Bound duplicate-identity contention tests with a retry loop. Do not assume an unbounded
   overlap.

9. **Match test names to the verification filters.**
   A `-k` filter selects zero tests when the test name uses different words.
   For example, a test name can use `run` where the filter uses `launch`.
   Run each filter and confirm a non-empty selection.
   Rename tests or add coverage until each filter selects its intended tests.

10. **Delete stale re-prepare tests when reuse is removed.**
    Tests that assert fail-closed behavior on a second prepare describe deleted reuse behavior.
    Under the retained-receipt short-circuit, those tests no longer execute the code path.
    Delete them. Keep the failure-mode tests for the create-only path.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Fixed path with a run lease and a generation counter | The predecessor design kept one per-repository intake worktree at a fixed path, with a nonblocking run lease and a rebind protocol | A crashed or dirty run blocked every later run. Three ownership layers had separate failure modes | Make the worktree ephemeral per launch. Prove liveness with the launch's own owner lock |
| PID or heartbeat file as liveness proof | Rejected design alternative: store a PID or timestamp in the ownership record | PIDs are reused, and a timestamp cannot prove that the lock owner is alive | Make a held nonblocking advisory lock the liveness proof. Successful acquisition proves the previous owner is gone |
| ContextVar-scoped reentrancy for the owner lock | Observed during implementation: store the "already holds the lock" flag in a ContextVar | A copied context made a second manager instance skip the acquisition. It masked duplicate-launch contention | Keep reentrancy state on the instance. A different instance must always attempt the real nonblocking lock |
| Reuse and rebind with ancestry and SHA proofs | Observed during implementation: keep reuse-era tests that assert a second prepare fails closed | The create-only prepare retains the receipt and short-circuits. The stale tests stopped exercising the code path | Delete the reuse-era tests with the reuse code. Add failure-mode tests for the create-only path |
| Concurrent lock creation in a contention test | Observed during implementation: two contenders each created the lock file with `O_CREAT` | On a distributed mount, the two opens produced distinct inodes. Both acquisitions succeeded and the test did not contend | Pre-create the lock file before starting the contenders. Bound duplicate-identity contention with a retry loop |
| Cleanup inside the worker-pool shutdown step | Rejected design alternative: remove the intake when the worker pool shuts down | Consumers still need the intake path during finalization and the final summary | Clean up in the coordinator's outermost `finally`, after both lanes join and the summary finishes |

The ContextVar reentrancy, stale re-prepare test, and lock-creation race rows come from the
implementation session. The other rows are rejected design alternatives from its planning.

## Results & Parameters

### Configuration

```text
registration:      <state-root>/intake-registration.json          mode 0600, schema 3
launch tree:       <state-root>/launches/<launch-identity>/       mode 0700
owner lock:        launches/<launch-identity>/owner.lock          nonblocking exclusive
receipt:           launches/<launch-identity>/receipt.json        schema 3, generation 1
ownership key:     <repository-identity>:intake                  registration (durable)
                   <repository-identity>:intake:<launch>         receipt (per launch)
metadata lock:     Git common-directory lock, nested inside the owner lock
cleanup order:     worker lanes stop -> resumable records -> final summary -> cleanup
cleanup failure:   warning + event with retained path; exit code unchanged
crash recovery:    kernel releases locks -> next launch's sweep removes proven leftovers
```

### Expected Output

- Each launch has its own intake directory below `launches/`. Two concurrent launches for one
  repository prepare distinct trees.
- Preparation writes the durable registration and receipt only after the post-add proofs pass.
- After a clean run, the launch tree and the Git worktree registration are gone. The
  `build/.worktrees` tree below the durable state root is untouched.
- A dirty or damaged abandoned tree logs a preserved warning. It does not block the new
  launch's own intake.
- A cleanup failure reports the retained path and the runbook name. The computed exit code
  does not change.
- After a SIGKILL, the next launch's sweep removes the proven leftover without operator action.

## Verified On

- A repository-intake worktree migration in an automation pipeline: focused unit and
  cross-process suites passed locally. The suites included a real-subprocess SIGKILL sweep test
  and a coordinator shutdown matrix. The change was under review. See
  [notes](automation-ephemeral-per-launch-worktree-lifecycle.notes.md).

## References

- [Concurrency-safe bounded lifecycle for diagnostic event logs](automation-event-log-retention-concurrency-safe-bounded-lifecycle.md)
  — the same held-advisory-lock activity proof and the warn-preserve-unchanged-result cleanup
  rule for diagnostic logs.
- [Git worktree parallel execution lifecycle](git-worktree-parallel-execution-lifecycle.md) —
  worktree classification, creation races, and preservation-first cleanup.
- [Automation issue waves: durable merge-checkpoint rollout](automation-issue-waves-durable-merge-checkpoint-rollout.md)
  — strict exclusive locking, atomic durable writes, and lexically confined state paths.
