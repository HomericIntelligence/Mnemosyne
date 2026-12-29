---
name: backup-before-state-mutation
license: BSD-3-Clause
description: "Never mutate shared persistent state without a verified restorable snapshot of the affected scope first; when a full dump is impractical, snapshot exactly the mutation's effect surface with a manifest and restore instructions. Use before database writes, bulk deletes, revocations, or migrations, especially when full-backup tooling or volume makes naive dumps infeasible. Also use when a delete is justified by a claim that the data already lives in another location: verify that copy's coverage before deleting the original. For a reusable cache, identify the canonical copy and verify each duplicate by content identity and active-use checks before deletion. When a migration makes a new root canonical while the live configuration still pins the legacy root, resolve the pin first and keep both copies until it moves. A zero-reference scan of readable configuration does not prove non-use while a live consumer reads configuration you cannot read: ask the owner, and keep a name protected when the owner or a consumer re-creates it. For incremental rollback journals, derive each action from pre-mutation state and record an existing object's restore action only after its backup succeeds."
category: architecture
date: 2026-10-23
version: "1.5.0"
user-invocable: false
tags:
- backup
- mutation-safety
- snapshot
- restore-executability
- rollback-journal
- fault-injection
- operations
---

# Skill: backup-before-state-mutation

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-23 |
| **Objective** | Guarantee that every irreversible state mutation can be reverted from a verified snapshot, without letting full-backup cost block the gate |
| **Outcome** | Standing gate adopted mid-operation after a team directive; scoped-snapshot procedure engineered, verified, and used before the day's only database mutation |

## When to Use

Use this skill when:

- You are about to run a mutating command against shared or persistent state: database writes, bulk deletes, credential revocations, migrations, queue surgery.
- A revert path may be needed (incident response, first-time procedure, manually assisted recovery).
- A full backup is impractical: the datastore's volume is dominated by history you will not touch, the platform's dump client is not installed on your access nodes, or credentials for the backup tool are unavailable — but the mutation touches a small, identifiable scope.
- The user or a note says the data is "already backed up" elsewhere and you are about to delete the original (space cleanup, retiring a directory).
- An incremental mutation creates rollback entries while it backs up objects. A backup failure can make an incorrect entry damage the original state during recovery.
- A standing rule applies: "no changes without a backup." Treat the gate as part of the mutation, not optional prep.

## Verified Workflow

### Quick Reference

```text
1. IDENTIFY   the mutation's effect surface (objects it can create/change/delete,
              plus direct dependencies a restore would need, e.g. FK parents).
2. SNAPSHOT   every object in that scope — no mutation runs before this completes.
3. VERIFY     the snapshot (integrity check + content spot-check against live,
              e.g. row-count parity). An unverified dump is not a backup.
4. RECORD     manifest: timestamp, purpose, per-object counts, excluded scopes,
              executable restore instructions, snapshot location.
5. MUTATE,    then note the snapshot id next to the mutation in the change log,
              so any later revert can cite exactly which state it restores.
```

### Suggested Approach

Make the gate unconditional. "Backup first" fails in practice when it is slow or heavyweight, because the operator under time pressure skips the step exactly when risk is highest. A scoped snapshot that completes in seconds removes that failure mode. If the dump is expected to be slow, that is a signal to reduce scope, not to drop the gate.

Scope deliberately rather than fully when the datastore partitions cleanly. In a typical relational deployment the bulk volume is append-only history (telemetry, events, metrics) that no credential or configuration mutation can touch, while the mutable domain (accounts, entitlements, registry, desired-state) is small. Snapshot the mutable domain in full plus the mutation's dependencies; record the excluded scopes explicitly in the manifest so a restorer later knows precisely what is not covered. Never let "we could not dump everything" degrade silently into "we dumped nothing."

Make restoration executable, not aspirational. Put the exact restore commands (or a pointer to them) in the snapshot directory itself, keep a machine-readable manifest, and prefer formats that restore per-object (per-table CSV/COPY dumps restore selectively; opaque full-system dumps often cannot be read without the original tooling). When platform tooling is missing, use the application's own client library export (e.g. `COPY ... TO STDOUT`) — tooling independence matters more than format elegance.

Verify before you depend. Check decompression integrity and parity of counts against live objects. Then mutate, and leave the coupling record: snapshot id ↔ mutation id, in whichever log is canonical for the operation. See [notes](backup-before-state-mutation.notes.md) for the generalized procedure, manifest fields, and verification checklist used in production.

### Make each rollback entry agree with the pre-mutation state

An incremental mutation can build a rollback journal while it backs up objects one at a time. A journal entry authorizes a recovery action. Do not record that action before the state and backup that authorize it are known.

1. Read the pre-mutation inventory. Classify each object as absent or present independently of the rollback journal.
2. For an absent object, use a distinct create marker only when the mutation can create that object. Never use this marker for an existing object or an incomplete backup.
3. For a present object, complete and verify its backup before you add its restore entry. If the backup fails, stop before that object changes and leave no rollback entry for it. Recovery must treat a missing entry as no authorized action, not as permission to delete.
4. If the implementation must reserve an entry early, use an explicit pending state that recovery ignores. Do not overload a create marker or an empty value as a pending state.
5. Inject a backup fault for an existing object. Assert that the operation fails before mutation, recovery does not delete the object, and its original content remains. Add a separate absent-object case to prove that the two branches stay distinct.

### Verify a claimed existing copy before deleting the original

A statement that data is "already backed up elsewhere" is a claim, not a snapshot. Check it before the delete:

1. Compare coverage, not just existence: the date or ID range, the file count, and the total size of the claimed copy against the original. A destination that holds an older period or a different subset is not a backup of the newer data.
2. Do not match by filename alone. The copy may use another layout or naming scheme, so a zero-match name search does not prove the copy is missing. Match by directory layout, date folders, or a content identifier from a few sampled originals.
3. A search that times out on a large tree proves nothing in either direction. Narrow it (list date folders, sample a few items) instead of widening it.
4. If coverage is not confirmed, delete only the items that need no copy (rebuildable caches, build outputs, duplicates of data that remains). Keep the unconfirmed original. Report what you checked, what you found, and ask for the true location or an explicit "delete anyway".
5. Run a bulk delete on a slow shared filesystem as a background job with a log, and confirm its end marker before you report freed space.

### Reclaim duplicate cache copies

A cache can contain one canonical reusable copy and several per-run copies. Treat the canonical copy as the original. Delete a per-run copy only after all checks pass:

1. Identify the canonical copy from the cache's reuse path or configuration. Do not infer it from directory age or size.
2. If a migration designated a new canonical root, but a live consumer configuration still pins the legacy root, both copies are legitimate. The legacy copy is in use, and the new copy is the intended future location. Do not delete either copy. Change the consumer pin in a tracked change first, then retire the legacy copy in a separate change after the pin moves and the remaining checks pass. A pinned copy stays in use even when its content looks like a placeholder, so keep a small stub at a configured path and report the content gap. If either copy is unreadable, for example because of a permission denial, verification has failed: keep both and report the limit.
3. Compare immutable content: file size and the digest of a stable index, manifest, or data file. A matching directory name does not prove a duplicate.
4. Check the filesystem identity: `st_dev` and `st_ino` must be different, and the link count must be 1. Hardlinks and reflinks do not free their apparent size when you remove one name.
5. Check active use: no process has the copy as its current directory, open file, or memory map, and no scheduler job or live configuration pin references it. A recent write is also a keep signal.
6. Preview the exact paths and the bytes to reclaim. Delete only the verified copies. Keep the canonical copy, every recent or active copy, and every copy that a live pin references.
7. Verify that the canonical copy remains and that each target is gone.

A readable-configuration scan is not proof that an artifact is unused. A live component can read its configuration from a service-private record that the scan identity cannot read. If you cannot read one configuration surface of the live consumer, treat the artifact as possibly in use and ask the owner. An owner statement that production uses the artifact overrides a zero-reference scan. If a name is re-created after a move — a restored file or a symbolic link to a byte-identical copy — treat that name as protected: keep the link to the verified byte-identical content, list the name as protected in the cleanup tool, and do not move it again.

Use an explicit age gate when age is part of the decision. `find -mtime +1` matches entries older than 48 hours, not 24 hours. Use `-mmin` for a precise window, or `-mtime +0` for more than 24 hours, and make the log text agree with the expression.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Full-dump plan | Default first plan: take a complete dump before a targeted single-row revocation | No platform dump client existed on the access nodes, and the datastore volume (~0.4 TB) was ~99% history tables outside the mutation path; a full dump would have been the slowest, most fragile, least restorable option | Feasibility of the naive plan must be checked before promising it; volume dominated by unrelated history is itself the scoping signal |
| Unverified write path | First snapshot run crashed mid-write (text/binary mode mismatch in the compression writer) | Caught only because verification ran before the mutation; had the crash happened silently, the gate would have existed on paper with a corrupt snapshot behind it | Run verification as part of the gate, and re-run the whole snapshot from scratch rather than resuming a partial dump into the same directory |
| Trusting a stated backup | User said old logs were "in the archive directory"; first search looked for one filename there | A filename search found nothing because the archive used a different layout, and a broad content search timed out; the archive's date folders ended months before the originals' dates | Compare date range and counts of the claimed copy first; keep the original until coverage is confirmed |
| Stale duplicate inventory | Used an earlier directory listing and assumed a large duplicate still existed | A fresh check found that the path was already gone, so the deletion pass had no target | Re-enumerate and check each path immediately before deletion. Keep the canonical copy |
| Estimating reclaim from apparent size | Counted each cache copy at its full logical size and summed the directories | Hardlinked or reflinked copies share storage; removing one name frees much less than its apparent size | Check device, inode, and link count before you state the reclaim. Measure after deletion |
| Using `-mtime +1` for a 24-hour gate | Set a 24-hour age gate with `find -mtime +1` and labeled skipped entries as "modified within 24 hours" | `-mtime +1` matches entries older than 48 hours, so entries 43 to 47 hours old were skipped | Use `-mmin +1440` for 24 hours, or `-mtime +0` for more than 24 hours, and make the label match the expression |
| Treating the new canonical copy as the duplicate | Compared a legacy store copy and a new store copy by content identity, saw that live consumer manifests still pinned the legacy path, and labeled the new copy redundant | Deleting the new copy would destroy the designated future location; deleting the legacy copy would break the live consumers | Keep both copies until the consumer pin moves; make the pin change the tracked next step |
| Trusting a readable-configuration zero-reference scan | Scanned the repository, the deployed configuration, the public projection, and operational scripts for the artifact name, found no hits, moved the artifact, and labeled it retired | A live component read that exact name from a service-private record that the scan identity could not read; after the move the owner restored the name as a link to a byte-identical copy because production needed it | A zero-hit scan is not proof of non-use while a live consumer can read configuration you cannot read. Ask the owner, and treat a re-created name as authoritative and protected |
| Pre-registering a rollback create marker | Wrote the marker before checking the pre-mutation inventory and copying an existing object | The backup failed, and recovery interpreted the marker as proof that the mutation created the object. Recovery deleted the original object | Derive absence or presence from the pre-mutation inventory. Record an existing object's restore entry only after its backup succeeds. Leave no entry after a failed backup |

## Results & Parameters

### Configuration

```text
required:   snapshot of every object in the mutation effect surface
verify:     archive integrity check + live-parity spot check (row counts / file counts)
manifest:   timestamp, purpose, per-object counts, excluded scopes, restore commands, snapshot id
coupling:   mutation log references snapshot id; restore log references mutation id
exclusions: allowed only when justified by volume/irrelevance, and must be listed explicitly
rollback_inventory: pre-mutation absence or presence, independent of the journal
rollback_present: record restore only after the existing object's backup succeeds
rollback_absent: distinct create marker; never use for an existing object or failed backup
rollback_failure: no entry for an object whose backup failed; no recovery delete
rollback_test: inject an existing-object backup fault and assert original content remains
cache_canonical:  path reused by future runs
cache_duplicate:  equal content size and equal index or manifest digest
cache_identity:   distinct device and inode; link count 1
cache_active:     no cwd, fd, mmap, scheduler, or recent-write reference
cache_pin:        live consumer configuration path; a pinned copy is in use
cache_migration:  new root canonical, legacy root still pinned: change the pin first, delete neither copy
cache_unreadable: keep both copies and report the permission limit
cache_scan_scope: readable configuration only; unreadable live configuration is unverified, not absent
cache_owner_assertion: an owner statement overrides a zero-reference scan
cache_recreated_name: a reference restored after a move; keep it as a link to byte-identical content and list it as protected
cache_age_gate:   -mmin +1440 for 24 hours; -mtime +0 for more than 24 hours
```

### Expected Output

- Every irreversible mutation has a same-day verified snapshot whose scope provably covers the mutation.
- A revert can be executed from the snapshot directory alone (manifest + restore commands), without rediscovering procedure.
- Zero skipped backups due to dump cost; procedure time stays in the seconds-to-minutes range.
- A failed incremental backup leaves the existing object unchanged and gives recovery no permission to delete it.
- Only verified duplicate cache copies are gone; the canonical copy remains.
- A migration-state pair stays intact until the consumer pin moves; the pin change is tracked as a separate step.
- A name re-created by a consumer or the owner stays in place as a link to verified byte-identical content, and the cleanup tool lists it as protected.
- The reclaim estimate accounts for shared storage, and the result is measured after deletion.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Internal model-serving platform | Production rollout: standing "backup before any DB change" rule adopted mid-operation; snapshot engineered and verified before a credential revocation | [notes.md](backup-before-state-mutation.notes.md) |
| Private shared-filesystem cache | One canonical dataset cache and several per-run copies; the copies had equal content identity and no active users | Several copies were deleted; the canonical cache remained. See [notes](backup-before-state-mutation.notes.md#duplicate-cache-copy-evidence). |
| Private incremental file synchronization | Per-object backups and rollback during a merge | A backup-fault probe reproduced deletion of an existing object before the fix and verified content preservation after the fix. See [notes](backup-before-state-mutation.notes.md#rollback-journal-records-a-failed-backup-as-a-creation). |

## References

- Neighbor in the mutation-safety family (post-mutation unknown-outcome reconciliation): [reconcile-before-retry-mutation-status-loss.md](reconcile-before-retry-mutation-status-loss.md)
- Destructive local recovery gating (client-side mirror of this gate): [destructive-reset-requires-explicit-rejection.md](destructive-reset-requires-explicit-rejection.md)
- Repair a bulk delete that fails with permission denied: [rm-permission-denied-owner-readonly-repair.md](rm-permission-denied-owner-readonly-repair.md)
- Automated eviction with a quarantine rename: [sealed-tree-eviction-quarantine-commit-point.md](sealed-tree-eviction-quarantine-commit-point.md)
- Stable directory identity fields: [directory-identity-check-stable-stat-fields.md](directory-identity-check-stable-stat-fields.md)
