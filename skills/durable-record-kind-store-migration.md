---
name: durable-record-kind-store-migration
description: "Move one durable record kind from an old backing store to a new durable store and remove the old artifact for that kind. Use when a record kind leaves issue-backed or legacy storage for a database table, when durability gates on the old store handle still reject operations, when creation fences or read-model projections must move with the record, or when test doubles at the new boundary must keep the old reader's error classification."
category: architecture
date: 2026-12-30
version: "1.0.0"
license: BSD-3-Clause
user-invocable: false
tags: [persistence, migration, backing-store, durability, creation-fence, hydration, error-classification, projection, test-double, record-kind]
---

# Durable Record-Kind Store Migration

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Move one durable record kind from an old backing store to a new durable store, and stop every read, write, gate, and projection of the old artifact for that record kind. |
| **Outcome** | Operational. A record kind moved off an external document store to a database table; the old artifact produced zero production references; the full suite passed with new round-trip, hydration, restart, and clean-start coverage. |

Migration is not only CRUD replacement. Every operation that asserted durability
through the old store must gate on the new store. Creation fences, read models,
client transport methods, and test doubles change with the record. Supporting
evidence is in [the notes](durable-record-kind-store-migration.notes.md).

## When to Use

- A record kind (execution state, task packet, claim, lease, job record) moves
  from an old backing store (issue-backed documents, files, a legacy table) to a
  new durable store in the same service.
- The old store also holds other record kinds that stay there.
- The requirement says no old-store artifact may be created or read for the
  moved kind.
- A read model or projection used the old artifact as its target item.
- Tests simulate the old artifact and must keep their current assertions.

## Verified Workflow

### Quick Reference

```bash
# Inventory the old artifact's production touch points.
grep -rn '<old-artifact-label-or-marker>' src include

# Inventory every durability gate on the old store handle.
grep -rn 'requires .* persistence\|if (!old_store)' src include
```

Inventory the old artifact before editing, then prove zero hits in production
after editing. A zero-hit grep is the completion proof for the old artifact.

### Suggested Approach

1. **Inventory the full surface of the moved kind.** List these touch points:

   - read, write, and hydration paths (hydrate on boot, invalidate the cache on
     any uncertain write, re-hydrate before retry);
   - every operation whose contract says "durable" through the old store
     (exclusive claims, delivery or progress acknowledgement, parent wakeups);
   - creation fences and conditional attempt records;
   - read models and projections;
   - old-client transport methods used only by this kind;
   - tests that seed or assert the old artifact.

2. **Add the new store seam for the kind.** Use one table or collection keyed by
   the record id, with a `UNIQUE` constraint on the identity. Add the kind to
   the idempotent schema bootstrap and add a new schema version row. Serialize
   writes under the existing record mutex. Add a generation column only when
   the record protocol itself needs compare-and-swap; do not add one for
   decoration. Refuse a duplicate insert so the unique constraint replaces the
   old creation POST.

3. **Move every durability gate with the record.** Replace each
   `if (!old_store) throw "<op> requires old persistence"` with a gate on the
   new store. The memory-only fallback is "new store absent", not "old handle
   present". An old handle that is still attached must not make the record
   memory-only or durable through the old store. Import and intake paths that
   also need the old store for work resolution keep both checks, and state
   which check needs which store.

4. **Transfer the creation fence only for the migrated kind.** An old
   conditional attempt record exists to fence a POST to the old store, so the
   new store's unique constraint replaces it for the migrated kind: do not
   write the old fence when creating the moved record. Keep the old fence
   protocol and the old store unchanged for record kinds that remain there. If
   the old fence has phases (for example `prepared` to `creating` to `linked`),
   keep the phases and write the new durable row reference in the linked phase.
   Rename the link field with the type it now holds, require the new field in
   validation, and reject a retained document that carries only the old field
   name as malformed.

5. **Preserve the old reader's error classification at the new boundary.**
   Callers map malformed content to different outcomes: invalid identity or an
   ambiguous owner becomes a conflict with the reference withheld, while an
   unavailable or uncertain store becomes a retryable failure. Keep the same
   classes after the move. In test doubles for the new store, an unreadable
   document must produce a malformed or null row in the row list. Do not drop
   the row and do not throw during load: a dropped row lets a later creation
   pass, and a load-time throw moves the failure to the wrong class. Let each
   consumer (hydration, guard scan, import scan) classify the malformed row
   inside its own error path.

6. **Point read models at the canonical artifact.** A projection that attached
   the old record artifact (its node id and URL) must resolve and attach the
   canonical artifact the record references, such as the referenced work or
   plan issue. A record with no canonical reference produces no projected row
   or an unavailable row; never create a new artifact to project. Add the
   canonical artifact's identifier to the read query and to the mocked
   response, and keep the row URL equal to the canonical artifact URL.

7. **Delete the dead transport paths.** Remove old-store list and create
   operations that only the moved kind used, and remove the transport tests
   for those endpoints in the same change. Keep shared fence operations and
   operations that other record kinds still use.

8. **Verify with the full suite plus new-kind tests.** Prove:

   - production grep for the old label or marker returns zero;
   - the stored document round-trips byte-identical;
   - hydration on boot restores the record;
   - an acknowledged write survives a restart;
   - a clean start has zero records;
   - a duplicate identity is refused by the new store.

   Also attach the new store to every other test that constructs the service
   with only the old handle, and run integration tests with their external
   prerequisite installed.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | --------------- |
| Left durability gates on the old store | Moved reads, writes, and hydration, but kept claim, delivery, and wakeup gates on the old client handle | Operations threw "<op> requires old persistence" or became memory-only when only the new store was attached | Move every durability capability gate to the new store in the same change; the fallback gate is the new store. |
| Kept the read model on the old artifact | Projection still listed the old artifact and used its node id as the board item | Every row failed because the old artifact no longer exists | Project the canonical artifact the record references; update the read query and its mock response. |
| Test double skipped or threw on malformed rows | The fake new store parsed rows during load and dropped unparseable rows, or threw one exception before the per-row loop | A malformed history became an empty scan and created a record where it had to conflict, or changed the error class and reference withholding | Return a null or invalid row from the fake and let each consumer classify it in its own error path. |
| Removed writes only, left old client helpers and tests | Deleted the old create call, but kept the client list/create operations and their HTTP tests | Build failures from fixtures that overrode removed methods, plus tests for endpoints that no longer exist | Remove dead client operations and their transport tests together. |
| Trusted a gated integration test result without its prerequisite | A broker-gated integration test errored at broker start because the binary was absent; the run was read as an environment problem | Installing the broker exposed a real regression: a test constructed the service with the now-mandatory new store missing | Install the prerequisite and run the gated test before calling the suite green; update every test construction for the new store. |

## Results & Parameters

### Configuration

New record-kind table shape (no generation column unless the record protocol
needs compare-and-swap):

```sql
CREATE TABLE IF NOT EXISTS <record_kind> (
  row_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  record_id text NOT NULL UNIQUE,
  record jsonb NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);
INSERT INTO schema_versions(version) VALUES (<next>) ON CONFLICT (version) DO NOTHING;
```

Decision values:

| Decision | Value |
| -------- | ----- |
| Durable write gate | New store attached; never the old store handle |
| Creation fence for the moved kind | New store `UNIQUE` constraint on the record id |
| Creation fence for unmoved kinds | Keep the old fence path unchanged |
| Fence link field | New durable row reference; require it in validation |
| Schema version | Idempotent row insert; one row per applied version |
| Malformed test row | Null or invalid document row, classified by each consumer |

### Expected Output

- Production grep for the old artifact label or marker returns zero.
- The record kind round-trips byte-identical through the new store.
- Hydration restores records on boot; acknowledged writes survive restart.
- The full test suite passes, including the integration binary with its
  prerequisite installed.
- Documentation and the changelog state the new durable owner and the canonical
  artifact that remains in the old store.

## Verified On

| Project | Context | Details |
| -------- | ------- | ------- |
| private repository | Follow-up on a database migration of an execution-state record kind | Generalized pattern; see [notes](durable-record-kind-store-migration.notes.md). |

## References

- [Persistence backing-store choice from the test harness](persistence-backing-store-test-harness-driven-choice.md)
- [Testing env-gated live-broker GTest suite](testing-env-gated-live-broker-gtest-suite.md)
