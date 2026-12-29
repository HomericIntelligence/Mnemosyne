---
name: ephemeral-guest-state-round-trip
license: BSD-3-Clause
description: "Preserve host-owned workspace edits and resumable session state when an isolated guest is destroyed between runs. Use when a guest receives a staged worktree, a later lifecycle must resume the same session, linked-worktree control files contain host paths, or reconciliation failure must leave recovery state available."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [ephemeral-guest, session-resume, worktree-reconciliation, durable-state, linked-worktree, lifecycle, path-translation]
---

# Round-Trip State Across an Ephemeral Guest Lifecycle

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. Keep the headings and table
columns below so that the entry stays compatible with corpus retrieval. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Preserve workspace changes and session continuity when each execution gets a new isolated guest. |
| **Outcome** | Verified locally. A second guest resumed from durable state after the first guest was destroyed. A reconciliation failure kept the guest available for recovery and did not advance the durable session state. |

## When to Use

- An isolated guest receives a staged copy of a host worktree and is destroyed after execution.
- A later run must resume the same provider session with a new guest identity or different guest paths.
- A linked worktree or private configuration contains absolute paths that are valid only on the host.
- The host can change while the guest runs, so a wholesale copy-back can overwrite host-only work.
- A failed export can otherwise destroy the only complete copy of the guest edits or session record.

Do not use this entry for a stateless run that receives full context in each prompt and never resumes.
For a read-only host checkout whose runner needs only staged inputs and an evidence file, use
[node-local-mount-inputs](node-local-mount-inputs.md) instead.

## Verified Workflow

### Quick Reference

```text
1. Snapshot the host baseline and stage guest-only paths.
2. Run the guest and validate its result.
3. Reconcile guest deltas with the baseline and the current host.
4. Export the durable session record only after reconciliation succeeds.
5. Destroy the guest only after reconciliation and session export succeed.
6. Import the durable record before preparing a fresh resume guest.
7. Prove the full sequence across two different guest identities.
```

### Suggested Approach

1. **Give each state one owner.** The host owns the original worktree and the durable session store.
   The guest owns only its staged worktree, profile, and control metadata. Do not copy guest
   version-control metadata back into the host worktree.
2. **Translate paths only in the staged copy.** Rewrite linked-worktree pointers, common-directory
   pointers, index locations, and private configuration values to their guest-visible locations.
   Keep the host files unchanged. Include duplicate control records that the linked-worktree layout
   requires, and exclude unrelated worktrees from the staged common metadata.
3. **Take a baseline before launch.** Record host file content, executable mode, and directory shape.
   After execution, compare the baseline, guest result, and current host. Apply only guest deltas:
   creations, content or mode changes, and deletions. Preserve host-only changes. Refuse a path that
   changed on both sides, and keep both versions available for recovery.
4. **Order the commit point before teardown.** Reconcile the worktree first. Export the exact session
   record second, through an atomic replacement that preserves any prior record on failure. A failed
   reconciliation must not publish advanced session state. If either step fails, retain the guest for
   recovery. Destroy the guest only after both steps succeed. This ordering prevents durable session
   state from referring to edits that were not reconciled.
5. **Import before the next prepare.** A resume request must put the durable record in the private
   profile before staging starts. Validate that the record belongs to the requested session and uses
   the guest workspace identity. A fresh guest identity must not require any file from the previous
   guest.
6. **Test effects at the lifecycle boundary.** In the first run, make a guest edit and create a
   session record; assert host reconciliation and guest destruction. In the second run, use a
   different guest identity, require the imported record during preparation, and assert the same
   session identity. Inject a reconciliation failure and assert that the guest remains, the durable
   session record is absent or unchanged, and conflicting host content is preserved. Inspect staged
   control files to prove that no host-absolute pointer remains.

A successful first run or a helper-level export test is not sufficient evidence. It does not prove
that a fresh guest can resume after the original guest has gone.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Return and destroy after output validation | Treated a valid provider result as the end of the lifecycle | The guest still held the only new workspace edits and session record; teardown discarded both | Reconcile and export before teardown, and retain the guest when either step fails |
| Stage host control paths unchanged | Copied linked-worktree and private configuration metadata directly into the guest | The staged files referred to host-only locations, so guest version-control operations and path-bound configuration used the wrong targets | Rewrite every required pointer in the guest copy and leave host metadata untouched |
| Test one lifecycle only | Verified prepare, invoke, result parsing, and destroy in one run | The test stayed green without durable export, resume import, or recovery after reconciliation failure | Exercise a second fresh guest and a failure between result validation and teardown |

## Results & Parameters

### Configuration

```yaml
state_ownership:
  host: original worktree and durable session store
  guest: staged worktree, profile, and control metadata
staging:
  host_metadata: unchanged
  guest_paths: translated to guest-visible locations
reconciliation:
  inputs: host baseline, guest result, current host
  apply: guest-only content, mode, creation, and deletion deltas
  conflict: changed on both sides; refuse and preserve recovery state
commit_order:
  - reconcile worktree
  - export durable session record
  - destroy guest
resume:
  guest_identity: new
  durable_record: import before preparation
verification:
  success: two complete lifecycles
  failure: reconciliation fails before session export and teardown
```

### Expected Output

- The host contains guest edits and deletions but retains host-only changes and host control metadata.
- A fresh guest resumes the same session without access to the previous guest filesystem.
- A reconciliation conflict does not publish advanced session state or destroy the guest recovery copy.
- Staged configuration and linked-worktree control records contain only guest-visible paths.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An isolated-agent runtime | Review-driven hardening of staged guest execution | Hermetic tests covered two lifecycles, host-edit reconciliation, path translation, and failure retention. No live guest or provider run supplied evidence. See [notes](ephemeral-guest-state-round-trip.notes.md). |

## References

- [Node-local mount inputs](node-local-mount-inputs.md) — the different case where host inputs stay read-only and only staged evidence returns.
