# Notes: strict-pre-check-breaks-unstubbed-fixtures

Supporting evidence for the main entry. Generalized: product, host, and
account identifiers are removed.

## Source session

- One change that converted a lane/context pre-check from warn-and-continue to
  refuse. The refusal was the requested behavior.

## Observed divergence

- The same commit produced two different test outcomes:
  - On a shared login host: the affected tests passed.
  - In CI: the same tests failed deterministically.
- The cause: the tests' fixtures never stubbed the seam that the newly strict
  pre-check resolves. The login host supplied an answer from ambient state (an
  artifact resolvable through the real environment); CI has no such ambient
  state, so the strict pre-check refused.

## Applied repair

- The production check stayed strict. No production code was loosened, and no
  test was deleted.
- The affected fixtures were changed to publish one valid artifact under a
  temporary administrative root and to bind the resolver seam to that root, so
  the pre-check resolves it without host state.
- A focused test was added: it presents an invalid artifact and pins the
  refusal result and message.
- The repaired suite and the pinning test ran green in CI after the change.

## Why the pinning test matters

- Without a test that asserts the refusal, a later refactor could return the
  pre-check to warn-and-continue and no test would fail. The pinning test
  converts the strictness change from an unobserved property into an asserted
  contract.
