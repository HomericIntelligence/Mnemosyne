# Supporting evidence: dedicated preview read role and rollback flags

## Validation summary

- Focused behavior suite: 166 tests passed.
- Real-database integration created both roles, applied every migration to an empty database, executed all preview queries under the preview role, executed all native classic queries under the classic role, and asserted permission failures for excluded raw fields and unrelated tables.
- Owner-only input tests covered a valid file plus group-readable, directory, symlink, hard-link, oversize, multi-line, and invalid-UTF-8 inputs.
- Startup tests proved a failed preview pool leaves the classic pool available while preview reads fail closed.
- A fresh review found that narrowing the preview role alone broke classic access on a fresh database; the additive classic grant migration fixed that regression.

## Operational lesson

Deploying code without preview flags first gives a safe rollback point. The older revision rejects unknown flags during service restart. Removing the flags and reloading the unit before rollback is required for the service to start.

## Scope and limits

- The exact production owner enablement steps were documented but not executed in the learning session.
- Database role creation and service credentials remain owner operations.
- Do not copy role names, paths, hostnames, or project identifiers from a source deployment into another lesson; use the generic patterns above.
