# Notes: Config Fallback Source Validation Parity

Supporting evidence for `config-fallback-source-validation-parity.md`, from the session of
2026-12-29. Repository names, paths, identifiers, and issue numbers are omitted; the
mechanism is described in general terms.

## Incident

A Python CLI configuration reader resolved database connectivity values from two sources:

- primary: a credentials file that supplied a DSN and TLS settings;
- fallback: ambient environment variables used when the credentials file did not supply
  the setting.

The primary-source path validated the TLS inputs and raised a domain error for an invalid
value. The fallback branch returned the ambient values directly, with no validation. The
ambient DSN already had validation that the ambient TLS values did not.

A command-level test written to cover the administrative command's refusal path drove the
fallback source and exposed the unvalidated values. The fix applied the same validation to
the ambient TLS values at the reader, matching the file path and the existing ambient-DSN
validation. Focused unit tests and the command-level tests passed locally, and the merged
change passed the repository's required CI checks.

## Why the tests missed it

The existing tests for the reader injected a fake context that supplied already-resolved
values. They never executed the reader's source-selection branch, so the primary path was
covered and the fallback path was not. A test that parameterizes one invalid value over
every source fails on the fallback branch before the fix and passes after it.

## Corrections during review

Round one of review reported a missing test for the command's refusal contract. Writing
that test uncovered the production defect (the unvalidated fallback). The fix then covered
both the new test and the reader, and the parameterized invalid-value test extended to the
fallback source. No behavior change was hidden in the test.

## Adjacency checks (2026-12-29)

- `shared-default-fallback-single-source` covers default-value delegation and precedence,
  not validation of values from a fallback source.
- `config-explicit-path-fail-closed` covers explicit-path errors in layered configuration
  loading (missing-path fall-through), a different trigger and failure mode.
- `generated-config-helper-cross-generation-compatibility` covers validation across
  install, refresh, fallback, and rollback of a generated config and its helper interface,
  not source-level value validation.
- `tdd-workflow-and-test-coverage-expansion` covers test seams and coverage; this entry
  covers the configuration-reader parity rule.

## Freshness and discovery limits

The read-only and write-mode dependency resolution reported a freshness limit: the shared
checkout's current branch had one local commit ahead of `origin/main`, and the helper could
not refresh. The delivery base was verified directly: local `origin/main` equaled remote
`refs/heads/main` at the delivery base commit. Duplicate and open-PR discovery were
repeated against that delivery revision.
