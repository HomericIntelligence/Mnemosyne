---
name: owner-authorized-readonly-database-inventory
license: BSD-3-Clause
description: "Run an owner-authorized, bounded read-only SQL inventory on live deployment databases and report complete gate evidence without changing data. Use when an agent or owner requests a read-only count across active deployments, a zero result can close an evidence gate, or a shared database needs an owner-only credential and protected route."
category: tooling
date: 2026-12-22
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - read-only
  - database-inventory
  - evidence-gate
  - transaction-timeout
  - credential-boundary
  - protected-route
  - deployment-scope
  - tls
---

# Owner-Authorized Read-Only Database Inventory

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-22 |
| **Objective** | Run one bounded read-only SQL inventory on every active deployment database and return evidence that can close an evidence gate without changing data. |
| **Outcome** | Operational. A live shared-database inventory returned zero matching rows, recorded every required identity, bound, time, and limit, and closed the gate with no schema or data change. |

An inventory result is evidence only when the requester can see the exact query,
the transaction bounds, the database and deployment identity, the result, and
every deployment that remained unqueried.

## When to Use

- An owner or agent asks for a bounded read-only count or inventory on one or
  more live deployment databases.
- A zero or nonzero result decides whether a schema, record, or lineage change
  is required.
- A shared database serves several deployments and its rows carry cluster and
  deployment scope fields.
- The target database is reachable through an existing protected loopback
  forward and an owner-only deployment credential file.
- The required evidence includes transaction bounds, UTC time, `READ ONLY`
  confirmation, and limits for unqueried deployments.

Do not use this skill for migrations, repairs, role changes, or other writes.
Use the owning migration or development procedure for those actions.

## Verified Workflow

### Quick Reference

Record the bounds before execution, read the connection fields from the
owner-only deployment credential, and run the exact query inside one bounded
read-only transaction:

```sql
BEGIN TRANSACTION READ ONLY;
SET LOCAL statement_timeout = '5s';
SET LOCAL lock_timeout = '1s';
SHOW transaction_read_only;

SELECT current_database() AS database_name,
       current_user AS database_role,
       count(*) AS matching_rows
FROM <target-table>
WHERE <requested-predicate>;

COMMIT;
```

The two timeout values above are short example bounds. Use the requester's
values when supplied. Otherwise record the chosen values before execution and
do not describe them as owner-approved unless the owner approved them.

### Suggested Approach

1. **Bind the scope and evidence fields before you connect.** Read the current
   plan or request. List the active deployments from the registry or status
   records, and identify which deployments share one database and which use
   separate databases. Keep the requester's exact query and predicate. A
   partial deployment list, skipped query, timeout, or permission refusal is
   not zero evidence.
2. **Read the credential from its owner-only source.** Read only the deployment
   credential file through the owner-only reader. Do not inherit or auto-detect
   an ambient connection variable, client-library environment variable, or
   fallback file. Do not put a DSN, password, key, or credential value in argv,
   logs, commits, or posted evidence.
3. **Use the existing protected route with host-verified TLS.** Open the
   existing protected loopback forward to the target database. Dial the
   loopback address, but verify the TLS certificate against the configured
   server host name. If the credential file has no dial-host field and a direct
   connection fails or times out, pass the existing loopback route explicitly
   instead of changing the or relaxing TLS verification.
4. **Record the bounds, then run one read-only transaction.** Record the chosen
   `statement_timeout` and `lock_timeout` and the UTC start before execution.
   Start `BEGIN TRANSACTION READ ONLY`, set both bounds locally, verify
   `transaction_read_only=on`, run the exact requested query, and `COMMIT`.
   On timeout, refusal, or error, stop and report the count as unknown. Do not
   retry with wider privileges or no timeout.
5. **Check shared and separate deployment databases.** In a shared database,
   the target rows normally carry deployment and cluster scope columns. The
   requester's unfiltered query counts every scope, so an empty table returns
   zero for every deployment scope; add scoped counts for each named deployment
   when useful. Still inspect each deployment with a separate database. Record
   an inactive or unreachable database as a coverage limit, not as zero
   evidence.
6. **Capture the complete evidence set.** Record the deployment identity,
   `current_database()`, operator and database role, exact query, bounds
   recorded before execution, UTC start, database time, UTC end, transaction
   mode, commit result, row count, route identity without secrets, deployed
   source revision and migration identity, and durable evidence location.
   Post aggregate results only. Do not post row contents, feature-key user
   names, DSNs, or credentials.
7. **Report limits in the same reply.** Name every active deployment that could
   not be queried and give the safe reason, such as an inactive gateway or a
   refused connection. If the gate requires every deployment, do not claim a
   zero close until an authorized operator resolves each limit. Provide the
   evidence on the requested channel and link the owning issue; leave label,
   state, or closure changes to the owner or the requesting agent.
8. **Review the posted evidence before you finish.** Confirm that the reply
   contains no secret, row content, or unapproved credential detail, and that
   every number and timestamp matches the executed transaction and its bounds.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | ---------------- |
| Connect directly to the configured database host from a login host | Opened the connection with only the configured host when the credential file had no dial-host field | The direct connection timed out because the deployment route is reachable through the protected forward | Keep the existing protected loopback route and use it explicitly while TLS still verifies the configured server host name |
| Treat a shared-database zero as coverage for every deployment | Counted rows in the shared database and assumed no other deployment database existed | A separate development database refused the connection and its gateway was inactive, so the shared query could not prove that deployment state | Enumerate shared and separate databases; record an unreachable or inactive database as a limit, not as zero evidence |
| Run a supplementary lookup with a narrower viewer credential | Tried to query an extra metadata table with the read-only viewer role | The role had no permission on that table and the query was denied | Do not widen privileges for an auxiliary query; use only the requester-authorized credential and target query, and report permission limits |
| Use an existing query-wrapper script that reads an ambient connection variable | The wrapper read the current shell's credential variable instead of the selected deployment credential file | The credential boundary would not identify the selected deployment and could inherit stale or wrong connection settings | Read the owner-only credential file explicitly and pass the connection settings only inside the process |

## Results & Parameters

### Configuration

```yaml
inventory:
  transaction: READ ONLY
  bounds:
    statement_timeout: 5s
    lock_timeout: 1s
  credential_source: owner-only deployment credential file
  route: existing protected loopback forward
  tls: verify-full against configured server host name
  ambient_environment: none
  evidence_utc: [start, database time, end]
  output: aggregate count only
```

Use the requester's bounds when supplied. If the gate demands owner-approved
bounds and none are recorded, obtain the values before execution; do not label
self-chosen bounds as owner-approved.

### Expected Output

- The exact requested query returns one aggregate count with
  `current_database()` and the database role.
- The transaction reports `transaction_read_only=on`, both bounds match the
  values recorded before execution, and `COMMIT` succeeds without error.
- UTC start, database time, and UTC end are recorded with the source revision
  and migration identity.
- Shared-database scopes and separate-database limits are stated clearly; no
  unqueried active deployment is presented as zero.
- The posted evidence contains no DSN, secret, credential content, or row
  content.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Private deployment service | Live read-only inventory that closed an evidence gate, 2026-12-22 | Generalized details in [notes](./owner-authorized-readonly-database-inventory.notes.md). |

## References

- [Dedicated preview read role and rollback flags](dedicated-preview-read-role-rollback-flags.md)
- [Credential store canonical reader rule](credential-store-canonical-reader-rule.md)
- [Daemon startup environment provenance](daemon-startup-environment-provenance.md)
- [Acceptance check receipt requires explicit success](acceptance-check-receipt-requires-explicit-success.md)
