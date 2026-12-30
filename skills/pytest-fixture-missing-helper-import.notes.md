# Notes: pytest-fixture-missing-helper-import

Privacy-safe supporting evidence. Repository names, issue numbers, commit identifiers, and local
paths are withheld.

## Case: targeted run with setup-time missing fixture

- A targeted command selected four test files. The result was 69 passed, one warning, and 12 setup
  errors in about 24 seconds.
- All 12 errors had the same message at setup: `fixture '<fixture>' not found`. Six parameterized
  test functions ran for two earlier-release peers, which gives the 12 cases.
- The failing test module imported shared constants and a probe helper from a shared helper module,
  but it did not import the session-scoped fixture. The fixture definition lived in the shared
  helper module. Another test module imported and re-exported that fixture.
- The sibling module's import did not register the fixture for the targeted test module. Pytest
  raised the error during setup before the test body or peer probe subprocess executed. For those
  12 cases, no current-code assertion and no vendored earlier-release code ran.
- The read-only run made no file edits. The report classified all 12 errors as fixture-related and
  explicitly stated that the corresponding peer cases were untested.
- A module-local import in the requesting test module, or registration in an applicable
  `conftest.py`, gives pytest the fixture name in the namespace that requests it.

## Boundary

This failure has a fixture-registration cause. A missing fixture due to a leftover `@patch`
decorator changing mock argument order is a different cause and belongs to
[pytest-patch-decorator-to-shared-fixture-conversion.md](pytest-patch-decorator-to-shared-fixture-conversion.md).
