# SQL Store Migration Notes

Supporting evidence for
[`sql-store-migration-preserving-record-api.md`](sql-store-migration-preserving-record-api.md).

## Case Index

| Case | Verification | Material result |
| --- | --- | --- |
| Issue-body record store moved to PostgreSQL | verified-local | Existing route suite ported to an in-memory fake; new database suite and HTTP restart check passed |
| Fence token compatibility | verified-local | Compare-and-swap on a revision column reproduced the old zero-padded token validation |
| libpq transaction retry hazard | analyzed and verified by code review | A statement retry after connection loss could commit outside an open transaction; the client aborts and reconnects lazily |
| Multi-statement bootstrap through the parameterized call | observed failure | Server error: "cannot insert multiple commands into a prepared statement" |
| Package-manager option override location | observed failure | Options assigned in the requirements section fail with "Dependencies options were defined incorrectly" |
| Concurrent test flake | observed and fixed | Failing thread saw no HTTP response (client connect failure); retrying connect failures only removed the flake |

## Supporting Detail

### Schema used

- Five record tables, one per record kind, each with an identity row id, a
  unique resource id, a generation column, a document column, and timestamps.
- A command projection table with the command id as primary key, the record
  kind and id, generation, ordinal, status, and the full intent object
  (including acknowledgment facts).
- An event projection table with the controller-assigned sequence as primary
  key, the record kind, target id, and the full transition object.
- A fence table keyed by fence name with the attempting document and a
  monotonic revision column.

Record writes run in one transaction: one record insert or update, then the
command upserts and event inserts carried by the document. The record document
is the only hydration source, so responses stayed byte-identical.

### Fence behavior preserved

- The old store fenced on branch contents with a 40-character hexadecimal
  commit revision. The database fence uses a 40-character zero-padded decimal
  revision so the existing validation regex and readback comparison stayed
  unchanged.
- A first fence write is an insert that fails when the fence row exists.
  A conditional write updates only when the expected revision matches.
- The phase machine stayed the same: a creating attempt, then a linked attempt
  that records the durable row reference. A retained creating attempt still
  quarantines reads, dependent admissions, and commands until reconciliation.

### Failure injection mirrored in the fake

The in-memory fake mirrored the old mock client's failure injection:
fail before commit; commit then lose the response; empty acknowledgment without
commit; delayed create with explicit completion; fence write rejected before or
after commit; corrupt acknowledgment; lost fence acknowledgment after commit.
The real-client tests for the old backend stayed on the old mock because task
and import paths remain on that backend.

### Test-porting pitfalls found

- The old mock counted create attempts only for one record kind, by title
  prefix. The fake counted all creates, so assertions drifted by the number of
  prerequisite records. A per-kind attempt counter restored the meaning.
- One assertion checked the old client's updated-body list after an update
  transition. That assertion proved the durable write happened. It was mapped
  to the fake's committed-write counter, not removed.
- A concurrent import test failed with one thread at status 0 (no HTTP
  response). Instrumentation showed the client never connected; all successful
  responses still had the exact expected status distribution. The test now
  retries connection-level failures only, up to a small bound. A retried
  connect failure never reached the server, so it cannot duplicate a creation.

### Ephemeral database fixture

- Initialize with trust authentication, UTF-8, no locale, into a temporary
  directory.
- Listen on a private unix socket with TCP disabled. The socket directory path
  must stay short (107-character limit).
- Create the database, pass the connection string in an environment variable,
  and terminate the server on exit.
- Truncate all tables in each test to preserve the clean-start check.
- Name the fixture superuser explicitly in the connection string; otherwise the
  client defaults the user name to the operating-system user and connection
  setup fails with "role ... does not exist".

### Dependency wiring facts

- The Conan Center libpq recipe builds statically by default and exports the
  CMake package name `PostgreSQL` with target `PostgreSQL::PostgreSQL` through
  CMakeDeps (verify from generated files before linking).
- The recipe disables OpenSSL by default. Enable it in the configure section
  when the connection string may request TLS.
- The test build that does not use Conan located the client library with
  find_path/find_library plus a package-config fallback path.

### Verification evidence

- Route suite after the port: 498 tests passed, twice consecutively.
- New database suite: 5 tests passed (clean start, per-kind round trip with
  command and event projections, hydration on boot, command-ack persistence
  across restart with idempotent replay, fence conflicts).
- Main service test suite: 950 tests passed. Tests that need a broker binary
  installed in CI were excluded locally because the binary was absent.
- HTTP smoke: create a record, stop the server, start it again, read the same
  record with the fresh-hydration markers (`activity` unknown, observation
  state reconciliation required). All expected tables existed after bootstrap.
- Formatting check passed on all changed and new files.
- Limits: local verification only; no live production database, failover, or
  cross-host writer test. Static analysis ran under CI only because the local
  analyzer could not resolve standard library headers. The single-controller
  assumption of the service is unchanged.

## Provenance

- Captured from a local implementation and validation session.
- No remote or CI verification was recorded for this capture.
