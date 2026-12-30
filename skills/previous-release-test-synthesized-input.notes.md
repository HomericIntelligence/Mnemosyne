# Notes: previous-release-test-synthesized-input

Supporting evidence for the 2026-12-23 entry, amended 2026-12-30. Generalized;
no source-project identifiers, paths, host names, or issue numbers.

## Added shared-fixture branch

- **Scope.** A focused three-file test run executed 63 tests against two
  parameterized previous-release peers. Eight tests failed, all in one
  previous-release compatibility module. The other 55 tests passed.
- **Shared edge-case baseline.** One helper built a predecessor config tree and
  set the release-N global resource budget to zero for a dedicated projection
  test that proved the old peer ignores the new field. Four sibling tests reused
  the complete tree:
  - two expected a positive floor write to pass and then fail at a later
    boundary check;
  - one expected a positive replica start to pass before pin and rollback;
  - one expected a paired bounds write to reach an injected compare-and-swap
    failure.
  Current release-N validation rejected each positive operation because the
  effective floor was one and the derived ceiling was zero. A separate passing
  test in the same run proved that the zero budget intentionally rejects a
  one-replica start. The validation was consistent, so the shared fixture
  baseline was the defect.
- **Fixture interface failure.** The remaining two failures were one test
  parameterized over the two peers. The old-peer write completed. The new-reader
  fixture then tried to replace a read-only context root with
  `object.__setattr__` and raised a property setter error. No peer read ran.
- **Classification.** No failure was caused by peer code. The production
  exceptions did not show a current-code defect because each fixture violated
  the documented contract. The repair is a valid positive baseline for
  positive-operation tests, local use of zero only in the dedicated edge-case
  test, and construction-time root selection in the fixture.

## Added narrower-override branch

- **Scope.** A read-only focused previous-release compatibility test run executed
  one test file parameterized over two shipped peers. Two cases failed and 10
  tests passed. Both failures were in local configuration validation before the
  test called a released reader after the failing write.
- **Fixture setup.** The stored predecessor pair had minimum 0 and maximum 1.
  The test set a model-level elastic floor to 1, then changed the deployment-level
  elastic floor to 2 and expected a predecessor compatibility error.
- **Failure and resolver evidence.** The write was accepted and `pytest.raises`
  reported `DID NOT RAISE`. The production resolver gave precedence to the
  non-null model-level value, so the effective elastic floor remained 1. The
  compatibility condition `0 + 1 <= 1` remained true. Acceptance of the write was
  correct.
- **Classification.** Both failures were fixture expectation defects. They were
  not current-code defects and not peer-code defects. No source or test file was
  edited, and no repaired test was run.
- **Canonical disposition.** This branch adds a fixture-defect decision to the
  existing previous-release failure-attribution entry. It does not create a
  separate configuration-test entry.

## Verification record

For the added branches: focused local test output and source reads of the
fixture helpers, resolver precedence, and validation path. The original entry
remains bound to its verified CI delivery. The existing open pull request for
this entry was amended instead of creating a near-duplicate entry. The new
narrower-override evidence is from a read-only run; the test repair was not
executed.
