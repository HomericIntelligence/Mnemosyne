---
name: local-revocation-durable-across-refresh
license: BSD-3-Clause
description: "Keep a local revocation or other local deny in a cached authentication snapshot after a refresh replaces rows from a source that still reports the entity as active. Use when: (1) an offline or edge cache admits credentials and an operator can revoke a cached entry locally, (2) a refresh replaces cached rows from the authoritative store, (3) a versioned snapshot parser checks an exact field set, or (4) a local deny must keep the server-side revocation and tombstone path."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [authentication, credential-cache, offline-revocation, snapshot, refresh, tombstone, deny-set, backward-compatibility, fail-closed, durable-state]
---

# Local Revocation Durable Across Refresh

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Keep a local revocation or other local deny of a cached item after a refresh replaces snapshot rows from the authoritative source. |
| **Outcome** | Successful. A reviewed credential cache stores local revocations in a separate snapshot field, excludes those IDs at each state-install path and at the primary validation entry, and keeps the authoritative tombstone path intact. |

A cache that admits items from a refreshed snapshot holds a copy of the authoritative rows. If an operator revokes a cached item locally, the authoritative source can still report the item as active. A refresh that overwrites the row restores the item as live. A local revocation must therefore be its own durable state, separate from the row data that a refresh replaces.

## When to Use

- An offline or edge cache admits credentials, keys, or tokens, and an operator can revoke a cached entry while the authority still lists it as active.
- A refresh replaces whole rows from an authoritative snapshot and can clear a flag that is stored inside a row.
- A versioned snapshot parser checks an exact set of partition fields, and the new field must not break snapshots that already exist on disk.
- A local deny set must survive reload, refresh, publication, and recovery, and must not weaken or replace the authoritative tombstone path.

## Verified Workflow

### Quick Reference

```text
durable local deny set = sorted list of denied IDs in the snapshot envelope
parse: required old field set; accept old set or old set + new optional field
       absent optional field = empty set; malformed value = bounded error
install: exclude denied IDs from the row map at the single state-install function
validate: early deny at the primary validation entry before entry lookup
write: carry the set forward in every publish, recovery, and local-revoke writer
authority: row removal still becomes a tombstone; server revocation still applies
```

### Suggested Approach

1. **Store the denial outside the refreshed rows.** Keep one durable field for the denied identifiers in the snapshot envelope. Do not store the denial only as a flag in the row that a refresh overwrites. Serialize the field as a sorted ID list so the snapshot bytes stay deterministic.
2. **Make the parser backward compatible and bounded.** Require the old field set and accept either the old set or the old set plus the new optional field. Treat an absent optional field as an empty set. Reject a value that is not a list, contains an entry outside the ID format, or contains duplicates. Report one bounded error that does not echo secret values. The new writer always emits the field. An older reader with exact-set equality cannot parse the new snapshot, so confirm whether cross-version readers exist before you choose this shape (see [credential-change-older-strict-readers](credential-change-older-strict-readers.md) and [tolerant-reader-cross-version-records](tolerant-reader-cross-version-records.md)).
3. **Exclude denied IDs at the single state-install point.** Most caches install a parsed snapshot with one function that every load, refresh, and admission-reload path calls. Filter the denied IDs from the installed row map there so all paths get the same view. Also deny the ID at the primary validation entry before entry lookup. The second check keeps a denied ID out of service if a path installs state some other way.
4. **Carry the set forward in every writer.** List every function that writes a snapshot generation: refresh publish, alternate publish, offline publish, recovery republish, legacy-to-current upgrade, and local revoke. Each writer must read the current set and write it unchanged or with the new ID added. One writer that rebuilds the snapshot state from rows alone drops the denials.
5. **Keep the authoritative revocation path unchanged.** A refresh that no longer contains the row still creates the normal tombstone. A later server-side revocation still flows through that path. The local deny set names only locally revoked IDs and does not block tombstone logic.
6. **Lock the paths with behavior tests.** Revoke a live cached ID, publish a refreshed snapshot where the row is still live, and assert denial. Then assert that a second refresh, a reload from disk, and an admission refresh keep the denial. Then publish a snapshot without the row and assert the tombstone. Add parser tests for the old field set, the new field set, and malformed optional values.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ------- | ------- | ------- |
| Rejected alternative 1 (analyzed, not executed) | Store the revocation as a revoked flag in the cached row. | The next refresh writes the authoritative row, which still reports the item as live, and the row flag is gone. | Keep local denial outside the row data that a refresh replaces. |
| Rejected alternative 2 (analyzed, not executed) | Filter denied IDs in memory only, or only while parsing the snapshot. | An in-memory filter is lost on reload from disk. A parse-only filter misses a validation call on state that an earlier path installed. | Exclude denied IDs at state install and add an independent early deny at the validation entry. |
| Rejected alternative 3 (analyzed, not executed) | Rebuild snapshot state from rows in one writer path without the deny set. | A refresh or publish after a local revoke drops the set from the new generation and the revoked item is admitted again. | Enumerate every writer and carry the set forward in each one. |

The source session was an implementation review. It executed the passing behavior tests, not mutations of these alternatives. The causes above come from the reviewed code paths and test matrix.

## Results & Parameters

### Configuration

```yaml
snapshot_database_partition:
  required_fields: [epoch, published_at, rows, tombstones]
  optional_fields: [local_revocations]
  absent_optional_field: empty_set
  malformed_optional_value: bounded_error
admission:
  exclusion_point: snapshot_state_install
  independent_early_deny: primary_validation_entry
writers_carrying_forward: [refresh_publish, alternate_publish, offline_publish, recovery_republish, legacy_upgrade, local_revoke]
authority_path: [tombstone_on_row_removal, server_revocation_tombstone]
```

### Expected Output

- A locally revoked cached ID stays denied after a refresh that still reports it live.
- A second refresh, a reload from the snapshot file, and an admission refresh each keep the denial.
- A refresh that removes the row records a tombstone and keeps the denial.
- An old snapshot without the optional field parses with an empty deny set.
- A malformed optional field fails with a bounded error and no secret text.
- The authoritative revocation path still creates and applies its tombstone.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A private repository | Independent implementation review of one commit that adds durable local revocations to an offline credential cache. | The review inspected each load, refresh, publish, and validation path and ran the cache behavior tests locally. See [notes](../skills/local-revocation-durable-across-refresh.notes.md). |

## References

- [tolerant-reader-cross-version-records](tolerant-reader-cross-version-records.md)
- [credential-change-older-strict-readers](credential-change-older-strict-readers.md)
