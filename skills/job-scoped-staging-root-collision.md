---
name: job-scoped-staging-root-collision
license: BSD-3-Clause
description: "Diagnose and prevent concurrent replicas of one scheduler job deleting each other's node-local staged files. Use when: (1) a loader stages inputs from shared storage into a scratch directory whose name derives from a run or job identifier, (2) several replicas or engines of one checkpoint start inside one job, (3) a replica dies during load with FileNotFoundError under that scratch directory while another replica of the same job keeps running, (4) every retry of the losing replica fails the same way within minutes."
category: debugging
date: 2026-12-07
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [staging, scratch-directory, key-collision, multi-replica, scheduler-job, rmtree, weight-loading]
---

# A Job-Scoped Staging Root Deletes Other Replicas' Staged Files

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-07 |
| **Objective** | Find why the second replica of one multi-replica serving job always died during weight load while the first replica served. |
| **Outcome** | Every replica derived the same node-local staging directory from the scheduler job id and the checkpoint digest. Each loader cleared that shared root at startup and deleted windows while it loaded, so concurrent replicas removed each other's staged shards. Key per-writer scratch space by the writer identity and scope cleanup to what the writer owns. |

Two facts hid the defect. The staging key had three components (user, run id, content digest), and only the middle one was wrong: the run id resolved from the scheduler job id, which every replica of the job shares. And a single-replica-per-job deployment never runs two writers, so the code passed every pool test and failed only in the lane that colocates replicas.

## When to Use

- A loader or worker copies large inputs from slow shared storage into node-local scratch before use.
- The scratch directory name embeds a run scope: a scheduler job id, an allocation id, a user id, or a content digest of the source.
- One job can launch several replicas, ranks, or engines of the same workload on one node (a multi-replica serving lane, data-parallel ranks in one allocation, a retry inside the same job).
- A replica crashes during load with missing-file errors under the scratch directory while a peer replica of the same job keeps running, and every retry fails the same way.

## Verified Workflow

### Quick Reference

1. Read the failing log for the exact missing path. Extract the scratch root from it: the directory name components are the key.
2. Ask, per component: is this value shared by more than one concurrent writer of this job? A scheduler job id is shared by every replica the job launches. A user id and a source digest are shared by every replica of the same checkpoint.
3. Read the loader's lifecycle around that root: startup clear, per-file deletes, and final removal. Any `rmtree` or window delete on a shared root is the defect.
4. Fix the key, not the timing: derive the root (or a per-writer partition under it) from the finest concurrent writer identity — replica rank or world id, the replica's own port or step id, a process-unique token. A fallback chain that starts with a job-level value is a hazard: the first element is the one that collides.
5. Scope cleanup to ownership: a writer deletes only paths it created; a shared root is removed only when the last writer exits, or never (give each writer a root that dies with the writer).
6. Prove it with two concurrent loader instances that share the job id and the checkpoint: both must complete, and their stage roots must differ.

### Diagnosis in detail

The signature is asymmetric: one replica loads fully, the others die at a deterministic point with `FileNotFoundError` on a staged shard. After a failure, inspect the scratch root: if it holds only the windows of the survivor, a peer deleted the loser's files. The loser's own "staging enabled" line is absent because it never finished its first pass; do not read that as "staging was skipped". Retry loops make it worse, not better: each retry clears the shared root again, so the loser re-stages the full input every cycle and still loses the race.

Treat exit codes with care. A scheduler step that reports a kill-style exit (137) is often the parent reacting to the loader crash, not a memory or preemption event. Trace who deleted the file before trusting the exit code.

### Design rule

- Key per-writer scratch space by the finest concurrent writer identity, never by a scope the orchestrator shares across writers.
- Cleanup owns only what the writer created. Never `rmtree` a root another writer may hold open; remove a shared root on last-writer exit or not at all.
- A run-id fallback chain (job id, then port, then parent pid) is a collision hazard in multi-replica jobs because the first element is common to all replicas. Prefer a chain whose first element is writer-unique.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| 1 | Retried the failed replica, treating the missing shard as a transient staging error | Every retry cleared the same shared root and lost the same race; the failure was deterministic | A missing-file failure that repeats at the same path is a keying defect, not flakiness; stop retrying and read the key |
| 2 | Read the kill-style step exit as an out-of-memory or preemption event | The exit code was the parent reacting to the loader crash after the files vanished | Trace which process deleted the file before trusting the exit code |
| 3 | Re-verified the checkpoint on shared storage and its permissions | The source was intact; the scratch copy was the casualty | Verify the scratch copy's lifecycle, not only the source of the copy |

## Results & Parameters

- Reproduction: two loader instances, same scheduler job scope, same checkpoint, concurrent start. Defective keying: one crash within the first load window, then repeated identical failures. Fixed keying: both complete.
- Key shape to prefer: `<scratch-root>/<writer-unique-token>-<content-digest>` where the writer token is the replica rank, step id, port, or a process-unique value; the content digest alone does not separate two replicas of one checkpoint.
- Cleanup shape to prefer: per-writer window directories under the writer's own root; the writer deletes its windows and its root; no writer touches a peer's paths.
- Single-writer deployments mask the defect entirely: a key that is wrong only under concurrency still passes every one-replica test, so the behavior-first test needs two concurrent writers sharing the job scope.
