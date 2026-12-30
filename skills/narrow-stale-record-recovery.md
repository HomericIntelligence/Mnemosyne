---
name: narrow-stale-record-recovery
description: "Recover one durable record whose nested object fails strict validation, without weakening the shared reader. Use when: (1) a shared parser raises a nested validation error that ends one operation with an opaque terminal failure while that operation can recover, (2) other callers of the same parser must keep their current fail-closed error mapping, (3) a stale record must be archived before it is reset, or (4) the reset copy must pass the normal strict parser before any write."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - stale-record
  - recovery
  - read-boundary
  - fail-closed
  - durable-record
  - archive-before-write
  - schema-version
  - lock
---

# Narrow Stale-Record Recovery at One Read Boundary

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Recover one stale nested record for a single operation, keep every shared reader strict, and write a valid successor under the owning lock. |
| **Outcome** | Successful. Only the recovery caller translates the nested validation error into a typed recoverable cause. Under the lane lock, the host archives the exact stale bytes, rewrites a valid plain successor, and continues the existing operation with a fresh nested object. Valid records and non-recovery callers keep their current behavior. |
| **Verification** | verified-local: the focused recovery, translation, finalization, and admission tests failed before the repair and passed after it. The affected suites passed with 725 tests. Lint, format, and type checks passed on the changed files. |

## When to Use

- A durable record contains a nested object. The nested object fails a strict identity or schema check, so the shared parser raises a validation error.
- One operation can recover from the stale record and continue. The shared parser also serves callers that must keep their current terminal error mapping.
- A stale record needs a reset that keeps the live worktree and branch, archives the old bytes, and rebuilds the nested object once.
- A reset helper for parseable records cannot handle the stale record because the record no longer parses.
- Do not use this skill for schema skew across two deployed releases. Use
  [tolerant-reader-cross-version-records](tolerant-reader-cross-version-records.md) for that case.

## Verified Workflow

### Quick Reference

```text
shared reader: unchanged, strict
one recovery caller: catch only the nested validation error -> typed recoverable cause
under the owning lock:
  1. re-read with the hardened reader; require the same stale shape
  2. if a valid record replaced it: stop with no mutation
  3. copy -> drop the nested field, set the older schema_version, advance the generation
  4. validate the copy with the normal strict parser, then check owner identity
  5. archive the exact stale bytes to one owner-only sibling and fsync the state directory
  6. write the successor atomically and confirm the result by read-back
  7. continue the existing operation once; rebuild the nested object with a new token
```

### Suggested Approach

1. **Keep the shared parser and generic reader strict.** Do not relax the shared parser or the shared reader to accept the stale record. If you move the tolerance into the shared parser, every caller changes its error mapping. A finalization job that must return its own terminal error can then return a timeout. A commit or admission job can turn an ownership error into a timeout. Add a regression test for each non-recovery caller: corrupt the stored record, run that caller, and assert the exact current error code.
2. **Add one target-only reader at the recovery caller.** Call the shared reader. Catch only the nested validation exception. Raise the typed recoverable cause and chain the original exception. Let every other failure propagate unchanged: a missing record, an unreadable file, a malformed envelope, an unsupported schema version, or a foreign owner.
3. **Recover only under the owning lock.** The caller already holds it. Re-read the live record with the hardened reader: bounded size, no symlink following, regular-file and mutation checks, and duplicate-key rejection. Require the record to still be the stale shape. If a valid record replaced it, return without a mutation. Do not use a helper that requires an absent or unregistered worktree, and do not delete the record.
4. **Build and validate the reset copy before any write.** Copy the raw payload. Remove the nested field. Set the older schema version explicitly. Remove only the recovery obligation and advance the generation. Validate the copy with the normal strict parser before the archive or the write. Then run the normal ownership check on the validated copy.
5. **Archive the stale bytes before the successor write.** Write the exact stale bytes to a unique sibling with owner-only permissions, then fsync the state directory. Do not log the stale contents. The warning names only the item identity, the typed cause, and the archive path. A failed successor write leaves the original live record in place; the archive is durable diagnostic evidence, not a permission to change the worktree.
6. **Write the successor atomically and continue the existing operation once.** Use the existing receipt writer and confirm the result by read-back. Do not add a retry loop. Continue the same operation with the reset record. Rebuild the nested object from current evidence with a new unique token and the advanced generation. Do not take the "not applicable" branch that prepares new state and abandons the preserved worktree. Keep the worktree, branch, registration, and content snapshot unchanged.
7. **Keep writes strict.** A write that carries the same invalid nested value must still fail and leave the stored record unchanged. Add a test for that.
8. **Test both sides of the boundary.** Pin the translation at the target reader and the original exception at the generic reader. Pin the archive bytes and owner-only mode, the preserved worktree, and the fresh nested object. Pin the stage or operation re-entry result. Pin the non-recovery error mappings, and pin the failed successor write with one archive and no retry loop.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Translate the nested validation error in the shared receipt parser | Moved the tolerance into the shared `from_dict` parse path | Other callers silently changed their error mapping: a finalization job could report a timeout, and a publication admission job could lose its ownership error | Translate only at the one recovery caller. Pin every non-recovery mapping with a stored-record corruption test |
| Reuse the absent-lane cleanup helper | Called the existing reset helper for absent or unregistered checkouts | That helper deletes records and requires a missing checkout. It cannot recover a present dirty worktree and it discards the diagnostic bytes | Write one recovery helper that archives the stale bytes and keeps the worktree and its records |
| Reset the record without validating the reset copy | Built a copy, then archived and wrote it directly | A closed schema-1 parser rejects leftover fields or a wrong version. An invalid successor would poison the record after the archive | Build the copy, run the normal strict parser on it, then check ownership before the archive and write |
| Drive the full stage from its start entry with the stale record already on disk | Placed the corrupted schema-2 record before the discovery phase of the end-to-end test | Discovery also reads the receipt and rejects a schema-2 record at a clean-writer check before the recovery path runs | Put the stale record where the recovery read boundary is reached. Start the test at that state or place the corruption after the discovery phase |
| Retry the claim operation in a loop | Added a second attempt after the reset | The claim path is single-shot by design. A loop hides a failed successor write and can arm two objects | Continue the existing operation once. Let a failed write return the terminal result |

## Results & Parameters

### Configuration

```yaml
narrow_stale_record_recovery:
  shared_reader: unchanged_strict
  translation_site: one_recovery_caller_only
  translation_catch: nested_validation_error_only
  recover_under_lock: owning_lane_lock
  recheck: still_stale_else_no_mutation
  reset_copy:
    drop_nested_field: true
    set_schema_version: older
    remove_recovery_obligation_only: true
    advance_generation: true
    validate_with_normal_parser: true
  archive:
    before_successor_write: true
    exact_stale_bytes: true
    permissions: "0600"
    unique_sibling: true
    fsync_state_dir: true
    log_stale_contents: false
  successor_written: atomically
  successor_write_failure:
    original_live_record_kept: true
    archive_superseded_diagnostic_only: true
    retry_loop: false
  continue_once:
    rebuild_nested_from_current_state: true
    new_unique_token: true
    not_applicable_branch: false
  writes: strict
```

### Expected Output

- The recovery caller returns its normal success result. The stage or operation re-enters its work state.
- The stale bytes are preserved in one unique archive with owner-only permissions.
- The live record is a valid successor with the older schema version, no nested field, and an advanced generation.
- The operation rebuilds the nested object from current evidence with a new token and the advanced generation.
- The worktree, branch, registration, and content snapshot do not change.
- Non-recovery callers keep their exact prior error codes. A failed successor write leaves the stale live record and the worktree intact, with no retry loop.
- A write with an invalid nested value fails and leaves the stored record unchanged.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Anonymized durable-lane workspace manager | A schema-2 lane receipt whose nested claim failed identity validation | The focused recovery, translation, finalization, and admission tests failed before the repair and passed after it. See [notes](narrow-stale-record-recovery.notes.md) |
| Same local suite | Affected automation and source-workspace suites | 725 tests passed; lint, format, and type checks passed |

## References

- [tolerant-reader-cross-version-records](tolerant-reader-cross-version-records.md) — strict writes and read-boundary tolerance for a record that crosses release boundaries. This skill adds the same-release stale-record reset and the target-only cause translation.
- [typed-boundary-cause-diagnostic-on-exit](typed-boundary-cause-diagnostic-on-exit.md) — keep the stable boundary message and name the cause.
- [backup-before-state-mutation](backup-before-state-mutation.md) — archive the exact bytes before a state mutation.
