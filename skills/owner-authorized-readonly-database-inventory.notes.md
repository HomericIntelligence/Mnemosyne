# Notes: owner-authorized-readonly-database-inventory

Privacy-safe supporting evidence. Product, organization, issue, host, account,
path, model, and version identifiers are generalized.

## Source engagement

An owner-authorized read-only inventory request asked for an aggregate count on
every active deployment before a record-removal change could proceed. The
shared production database served several deployments, with rows scoped by
cluster and deployment keys. The request required explicit evidence for each
deployment, a read-only transaction with short bounds, UTC times, and safe
limits for any deployment that could not be queried.

## Observed run and evidence

- Connection fields were read explicitly from the deployment's owner-only
  credential file through a descriptor-anchored reader. No ambient connection
  or client-library configuration was used.
- The existing protected loopback forward carried the connection. The TLS
  certificate was verified against the configured server host name. A direct
  connection to the configured server host from the login host timed out; the
  loopback forward with explicit server-host verification succeeded.
- The bounds `statement_timeout=5s` and `lock_timeout=1s` were recorded before
  execution.
- `BEGIN TRANSACTION READ ONLY` reported `transaction_read_only=on`; both
  bounds matched the recorded values; `COMMIT` succeeded with no error.
- The database returned the expected shared database name and the deployment
  database role. The exact query returned zero matching rows; the target table
  contained zero total rows across all deployment scopes. Scoped counts for the
  named deployments were zero.
- The evidence reply recorded UTC start, database time, UTC end, database name,
  database role, exact query, bounds, transaction confirmation, deployed
  release and source identity, migration set identity, and the durable comment
  location.
- One deployment lane used a separate database. Its configured endpoint refused
  the connection and its gateway was inactive. The reply recorded it as a limit
  and did not count it as zero evidence. Another deployment's owner-only
  credential lacked a dial-host field; the existing protected loopback forward
  worked when passed explicitly while TLS still verified the configured host.
- A supplementary lookup with a narrower viewer credential was denied on one
  metadata table. No privilege change was attempted. The requested target query
  ran with the deployment owner-only credential inside the read-only
  transaction.
- The requesting agent accepted the evidence, recorded the zero result, and
  closed the gate with no schema, data, lineage, or pool change.

## Failure and evidence limits

- The direct database connection without the protected forward failed by
  timeout.
- The separate development database was inactive and unreachable from the
  service account; this remains a stated limit.
- The narrower viewer role could not read one auxiliary metadata table. The
  requested table query used the deployment owner-only credential inside the
  read-only transaction.
- This evidence covers one successful bounded read-only inventory on a shared
  database. It does not prove that all deployments use one database or that an
  inactive separate database contains no matching rows.

## Disposition and duplicate check

Merged corpus candidates checked include live read-only release status probing,
dedicated preview read-role rollback flags, canonical credential reader rules,
lock-pool exhaustion diagnosis, offline CLI evidence reporting, and daemon
startup environment provenance. They cover CLI status probes, preview database
roles, credential reader fallbacks, migration timeouts, offline review, and
ambient environment inheritance, but none covers a bounded owner-authorized
read-only SQL inventory with recorded transaction bounds, an owner-only
credential boundary, shared and separate database coverage, and per-deployment
gate evidence.

Open-PR review inspected the changed flat main-skill content in the open pull
requests. The closest open entry, evidence-gated record retirement, covers a
live lifecycle evidence run and a hold-record closeout, not a bounded read-only
database inventory. No open candidate changes this intent. Disposition:
`create` one entry with notes.
