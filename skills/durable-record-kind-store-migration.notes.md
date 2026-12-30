# Notes: durable-record-kind-store-migration

Privacy-safe supporting evidence. Product, organization, issue, host, account,
path, model, and version identifiers are generalized.

## Source engagement

A service had already moved its control records from issue-backed documents to
a co-located relational database. A follow-up moved a second record kind (an
execution-state packet that cited a canonical planned issue) onto the same
database and removed the old issue artifact for that kind. The owner ruling
classified the moved record as execution state, not a task: no issue may carry
the packet, an intake reference, a claim, a workspace path, or a plan digest,
and the referenced canonical issue stays the only issue artifact.

## Observed changes and evidence

- The database seam gained dedicated packet methods (load, create, update)
  backed by one table keyed by record id with a `UNIQUE` constraint. The table
  has no generation column because packet writes serialize under the record
  mutex and the packet protocol has no compare-and-swap. Schema bootstrap added
  a new idempotent version row.
- Hydration, persistence, the work-acquisition guard scan, and import
  reconciliation read durable rows instead of issue enumerations.
- The issue-POST creation fence was removed for the moved kind because the
  unique constraint replaces it; the conditional attempt fence for intake
  imports stayed on its state branch and now links the durable row reference
  (renamed link field). Retained documents with the old link field are rejected
  as malformed.
- Durability gates moved from the old client handle to the database handle for
  claims, durable delivery updates, and parent wakeups. Intake imports still
  require the old client for canonical work resolution and keep both checks.
- Client list/create operations used only by the moved kind were removed with
  their HTTP transport tests.
- The read-model projection read rows from the database and projected the
  canonical referenced issue: the read query gained the issue node id, the row
  URL became the canonical issue URL, and a row without the canonical reference
  becomes failed/unavailable rather than creating an issue.

## Failure evidence from the migration

- After the first pass, operations whose gates still named the old client threw
  "requires GitHub persistence" (generalized: requires old-store persistence)
  or fell back to memory-only when only the database was attached. The gates
  had to move, not only the CRUD paths.
- The projection failed as degraded until the canonical issue node id and URL
  were used and the mocked read query response included the id field.
- A test double for the new store initially skipped unparseable documents and
  later threw a single exception during load. Both changed behavior: a
  malformed history became an empty scan and created a record instead of
  conflicting, and the error class changed. Returning a null row fixed both:
  hydration raised its runtime error, the guard raised its reconciliation
  error, and the import scan withheld the conflict reference.
- A pre-existing test constructed the service with a null database handle.
  It only ran once a broker binary was installed locally; before that, the
  suite failed at broker startup and the failure was mistaken for an
  environment limit.
- The full suite passed with 948 tests after the change, including the broker
  integration test. New record-kind coverage included byte-identical round
  trip, hydration on boot, acknowledged write persistence across restart, and
  clean start, both through the in-memory fake and through a live database when
  its test connection setting is present.

## Verification limits

- The live-database tests skip when the test database connection setting is
  absent, as they did before the change.
- A formatter and static-analysis toolchain were not installed locally; the
  changed files were checked with a portable formatter, and one pre-existing
  formatting difference in an unrelated file was left unchanged.
