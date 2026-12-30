---
name: sql-store-migration-preserving-record-api
description: "Move durable control records from an external record backend such as issue bodies to a SQL database while API responses stay byte-identical. Use when an existing persistence layer must swap backends, route tests mock the old backend, or conditional creation fences must keep their recovery behavior."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - persistence
  - sql
  - postgresql
  - libpq
  - migration
  - api-compatibility
  - conditional-write
  - compare-and-swap
  - test-fake
  - ephemeral-database
  - cpp
---

# SQL Store Migration That Preserves the Record API

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Move durable control records from an external document backend to a SQL database without API drift or loss of creation-fence recovery. |
| **Outcome** | successful; verified locally with a focused route suite, a new database suite, and a restart smoke check. |

## When to Use

- Durable control records (resources, commands, events) live in issue bodies or another external document backend, and the move to a SQL database must keep HTTP responses byte-identical.
- Existing route tests mock the old backend client, and they must keep running without a live database server.
- Creation paths use conditional-write fences (attempt phases plus compare-and-swap) whose recovery behavior must not change.
- A C++ service adds a PostgreSQL client such as libpq and still passes strict compiler and test gates.

## Verified Workflow

### Quick Reference

```text
one table per record kind, keyed by resource id plus generation
whole document in one column; commands and events as transactional projections
keep record references and fence tokens in the old lexical shape
narrow store interface; port old route tests to a faithful in-memory fake
test real SQL behavior with a private ephemeral database fixture
never retry a statement after connection loss inside an open transaction
```

### Suggested Approach

1. **Choose one table per record kind, keyed by resource id plus generation.**
   Put the complete canonical record document in one document column. Keep
   embedded collections such as commands and events inside that document, and
   also write normalized child rows (command primary key, event sequence key) in
   the same transaction. Hydrate from the document column only. This keeps every
   response byte-identical without document assembly code, and the child tables
   supply queryable state and key uniqueness.

2. **Keep the reference shape and the fence token shape.**
   Validators and fences often check the lexical form of references and revision
   tokens, for example a decimal row identifier or a fixed-width padded revision.
   Give the new row identifier the same shape as the old external reference, and
   render a compare-and-swap revision as the same token format the old code
   expected. Then fence documents, validators, and tests stay unchanged.
   Replace remote conditional storage with a fence table keyed by fence name and
   a monotonic revision column. Keep compare-and-swap: a first write fails if
   the row exists; a conditional write succeeds only when the expected revision
   matches and returns the new revision. Keep the phase machine and the exact
   readback check.

3. **Put a narrow interface between the service and the store.**
   Define only: load all records, create a record, update a record, read a fence,
   write a fence. The service keeps its cache and its lock. The database
   implementation owns schema bootstrap, transactions, and reconnection.

4. **Port the route tests to a faithful fake; keep the old mock for paths that stay.**
   Give an in-memory fake the same failure injection the old client mock had:
   fail before commit; commit then lose the response; return an empty
   acknowledgment without commit; delay one create with an explicit completion;
   reject stale or duplicate fence writes; lose a fence acknowledgment after
   commit; corrupt one acknowledgment field. Keep the old mock for paths that
   stay on the old backend.
   When you port assertions, check that each mock counter keeps its meaning.
   A mock that counted attempts by title prefix for one record kind needs a
   per-kind counter in the fake. An assertion that watched an old "update" call
   proved that a durable write happened; map it to the new store's write counter
   and do not delete it.

5. **Test the real SQL behavior with an ephemeral server fixture.**
   Mirror an existing isolated-broker fixture: initialize a fresh data directory
   with trust authentication, listen on a private unix socket only so no TCP
   port race exists, create a fresh database, run the test binary with the
   connection string in its environment, and stop the server on exit. Truncate
   all tables per test to keep the clean-start property.
   Cover at least: clean start on an empty database with idempotent schema
   bootstrap; round trip for each record kind with command and event rows;
   hydration on boot; command acknowledgment persistence across restart with
   idempotent replay; and fence compare-and-swap conflicts.

6. **Apply the SQL client hazards before you write the client.**
   - Do not retry a statement after a lost connection while a transaction is
     open. The retried statement runs in autocommit outside the transaction and
     can leave partial writes. Abort the operation, invalidate the cache, and
     reconnect lazily at the next top-level operation.
   - Run a multi-statement schema bootstrap script through the simple-query
     path. The parameterized prepared-statement call rejects multiple commands.
   - Convert a padded revision token to its integer value before you compare it
     with a numeric column.
   - Put the superuser name in a fixture connection string. The client defaults
     the user name to the operating-system user.
   - Set package-manager option overrides in the configure section, not the
     requirements section. Confirm the imported CMake target name from generated
     files before you link it.

7. **Remove the old backend from the control path completely.**
   Delete the old list, create, and update calls, the old label or namespace
   string, the old fence calls, and configuration that existed only for the old
   fence. Rewrite each document statement that names the old storage. Search the
   repository for the old label; keep only unrelated identifiers that share the
   substring.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | -------------- |
| Reassemble documents from normalized rows | Split every field into normalized tables and rebuild the document on load | Field order and shape can drift, and the API must stay byte-identical | Store the whole document in one column and write projections in the same transaction |
| Retry after connection loss | Re-ran the failed statement on a fresh connection | The open transaction was gone, so the retry committed outside it and could leave a partial record | Abort, reconnect lazily, and retry only the whole top-level operation |
| Parameterized DDL bootstrap | Sent the multi-statement DDL script through the parameterized call | The server rejects multiple commands in a prepared statement | Use the simple-query path for the idempotent DDL script |
| Generic create counter | Let the fake count all creates for a mock that counted one record kind | Assertions compared different quantities | Add a per-kind attempt counter to the fake |
| Dropped write assertion | Deleted a test assertion on the old client's update list | The assertion proved the durable write happened | Map the assertion to the new store's committed-write counter |
| Retry all missing responses | Retried a concurrent test on every failed request | Retrying a real failure can duplicate a side effect | Retry only connection-level failures, which never reached the server |

## Results & Parameters

### Configuration

```text
record tables   one per kind: row id identity, resource id unique, generation, document
command rows    command id primary key, record, generation, ordinal, status, full intent
event rows      sequence primary key, kind, target, full transition
fence rows      fence name primary key, document, monotonic revision
bootstrap       idempotent CREATE TABLE IF NOT EXISTS plus a schema version row
database url    connection-string environment variable; fail closed when absent
test fixture    ephemeral server, trust auth, private unix socket, truncate per test
```

### Expected Output

- The existing route suite passes against the in-memory fake without a database server.
- The database test binary passes clean start, per-kind round trip, boot hydration, restart replay, and fence conflict cases.
- A record created over HTTP reads back after a server restart with the documented fresh-hydration markers.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| C++ control-plane service | Record store moved from issue bodies to PostgreSQL | Local verification: 498 route tests, 5 database tests, 950 service tests, and an HTTP restart smoke check. See [notes](sql-store-migration-preserving-record-api.notes.md). |

## References

- [Persistence backing-store choice from the test harness](persistence-backing-store-test-harness-driven-choice.md)
- [PostgreSQL placeholder type conflict](postgres-insert-placeholder-type-conflict.md)
- [Conan CMakeUserPresets duplicate preset collision](conan-cmakeuserpresets-duplicate-preset-collision.md)
- [PostgreSQL libpq documentation](https://www.postgresql.org/docs/current/libpq.html)
