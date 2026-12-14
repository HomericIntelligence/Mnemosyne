---
name: credential-issuance-live-key-cap-deadlock
description: "Remove numeric live-key caps from credential-issuance lifecycles: a register that conflicts on a live-key count dead-ends a holder whose local key material was lost. Use when: (1) a register endpoint returns a conflict tied to the number of a holder's live keys, (2) a holder's local key material is lost while the service still counts live keys issued to them, (3) retries or a discard-reissue loop re-enter the same conflict, (4) a follow-up reconcile of a refused register stays pending forever, or (5) a design review covers how many concurrent credentials a holder may hold."
category: architecture
date: 2026-12-09
version: "1.0.0"
user-invocable: false
tags: [credentials, lifecycle, register, conflict, pending, lost-key-material, design, supersession]
---

# Credential Issuance Live-Key Cap Deadlock

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-09 |
| **Objective** | Keep a credential-issuance register completable for every holder, regardless of how many live keys they already hold. |
| **Outcome** | Operational. The numeric live-key cap was removed from the register and the acknowledge; the duplicate-minted-key refusal, the one-active-credential index, and rotation supersession with a grace window remain the protections that matter. |

## When to Use

- A credential-issuance service refuses a new registration because the holder's live-key count reached a configured cap.
- A holder's local key material was lost or overwritten while the service still counts live keys issued to them.
- Retries, discard-reissue loops, or client updates re-enter the same registration conflict.
- A follow-up reconcile of a refused registration stays pending forever and the holder-visible error reports only "the service has not answered".
- A design review covers how many concurrent credentials a holder may hold.

## Verified Workflow

### Quick Reference

| Decision | Rule |
| -------- | ---- |
| Registration conflict | A register that conflicts on a live-key count cannot be fixed by resubmission: the count is unchanged by the refusal. Remove the cap; keep the duplicate-minted-key refusal. |
| Lost local material | The service-side live keys are unusable without the local material. A fresh register (not a rotate) delivers a new key when no cap applies. |
| Reconcile of a refused register | A reconcile of a register that inserted no row stays pending forever — it reads a durable answer that will never exist. Treat it as a designed dead end, not a delayed answer. |
| Recovery rotation | A rotate treats an unknown or absent prior key as advisory: it supersedes every live key of the holder in the scope and delivers a fresh key. |
| Restore guard | A restore of the prior material must tolerate the interrupted run's own read-only follow-up entries, and must refuse any follow-up that could have committed the new key. |

### Suggested Approach

1. **Classify the conflict before retrying.** Read the refusal's source, not only the holder-visible state: a conflict tied to a count never clears on retry, and a follow-up reconcile of a refused register reads an answer that will never exist. Retries reuse the input state.
2. **Remove the count check from the register and the acknowledge.** Keep the refusal of an exact duplicate minted key. Let the acknowledge supersede the previous current credential with a bounded grace, so a one-active-credential invariant holds without a count.
3. **Keep the restore guard exact about what commits.** A restore of the prior material must refuse when any follow-up operation could have committed the new key, but must tolerate the interrupted run's own read-only follow-ups. Pin both directions with tests.
4. **Cover the migration path separately.** A legacy store needs a one-time migration tool to move its material into the canonical form; the lifecycle readers must not silently fall back to the legacy file.
5. **Reissue through the lifecycle, not the database.** The administrator fallback supersedes and re-issues through the same lifecycle so the audit, the verifier, and the sync state stay consistent.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | ---------------- |
| Discard-reissue loop | Clear the local store and journal on a refused register, then re-register. | The refusal was the live-key count: the count did not change, so every re-register returned the same conflict. | A count-based conflict is a design decision, not a transient fault — remove the count or route to an administrator reissue. |
| Rotate recovery on an interrupted journal | Restore the prior material through a rotate recovery after a refused register. | The restore guard demanded an exact one-operation journal, but the interrupted run had left a read-only follow-up entry beside the root operation. | The guard must distinguish committing follow-ups from read-only ones; pin both directions with tests. |
| Trust the pending signal | Treat "the service has not answered" as a delay and wait. | The follow-up reconcile of a never-inserted register stays pending forever; the real refusal was the root register's conflict, never surfaced. | Surface the root refusal at the holder; a pending follow-up of a refused request is a dead end. |

## Results & Parameters

### Configuration

```yaml
credential_lifecycle:
  register:
    conflict_on_duplicate_minted_key: true
    conflict_on_live_key_count: false   # removed
  acknowledge:
    supersedes_previous_current: true
    grace_window: bounded
  reconcile:
    of_refused_register: pending_forever   # designed dead end; never resurface
  restore_guard:
    root_operation_must_match_answer: true
    read_only_followups_tolerated: true
    committing_followups_refused: true
```

### Expected Output

- A register succeeds for a holder at any live-key count; the acknowledge supersedes the previous current credential with the documented grace.
- A restore keeps the prior material and clears the journal when nothing committed, and refuses when a follow-up committed.
- No pending follow-up of a refused register remains blocking.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A multi-deployment credential-issuance service | A holder lost the local material for four live keys; the register conflicted at a cap of two; the removal shipped with the next release | See [notes](credential-issuance-live-key-cap-deadlock.notes.md). |

## References

- [Comet user credential lifecycle diagnosis](comet-user-credential-lifecycle-diagnosis.md) — classify which lifecycle link failed before changing the service.
- [Credential store canonical reader rule](credential-store-canonical-reader-rule.md) — the legacy store is the migration tool's input, never a reader fallback.
