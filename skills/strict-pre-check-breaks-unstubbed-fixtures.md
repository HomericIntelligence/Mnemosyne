---
name: strict-pre-check-breaks-unstubbed-fixtures
description: "Bind a newly strict pre-check seam in the test fixtures instead of loosening the check. Use when: (1) a pre-check changes from warn-and-continue to refuse and existing tests start to fail, (2) tests pass on a shared login or development host but fail in CI on the same commit, or (3) a new refusal path needs a focused pinning test."
category: testing
date: 2026-12-01
version: "1.0.0"
user-invocable: false
verification: verified-ci
tags: [fail-open, pre-check, strictness, fixtures, seam, resolver, ci, login-node, refusal-test]
---

# A Strict Pre-Check Breaks Fixtures That Never Stubbed Its Seam

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-01 |
| **Objective** | Keep a newly strict pre-check strict, and move the fix into the test fixtures that never stubbed its seam. |
| **Outcome** | Successful. A lane/context pre-check changed from warn-and-continue to refuse. Existing tests failed in CI on the same commit that passed on a shared login host. The fixtures never stubbed the newly strict seam; the real host resolved it, and CI could not. Fixtures were taught to publish a valid artifact under a temporary administrative root and bind the resolver seam, and a focused test pinned the new refusal. |
| **Verification** | verified-ci: the fixture repair and the pinning test ran green in CI after the change; the login-host divergence was reproduced before the fix. See [notes](strict-pre-check-breaks-unstubbed-fixtures.notes.md). |

## When to Use

- A pre-check changes from warn-and-continue to refuse, and tests that did not touch the check start to fail.
- The same commit passes on a shared login or development host but fails in CI, with no flake pattern.
- A failure message names a missing or unresolvable record, path binding, or context that production code resolves at run time.
- You must decide whether to loosen a new refusal, delete a failing test, or fix the fixtures.

## Verified Workflow

### Quick Reference

```text
Tightened a fail-open check and tests fail in CI but pass on a login host?

1. Name the seam the check now resolves strictly (record, path, context, schema).
2. Do not loosen the production check and do not delete the tests.
3. In the fixture: publish one valid artifact under a temporary admin root.
4. Bind the seam in the fixture (resolver/path binding), not in production code.
5. Add one focused test that pins the new refusal with an invalid artifact.
```

### Suggested Approach

1. **Read the failure as a seam discovery, not as a regression.** A
   warn-and-continue check hid a dependency: the test environment resolved a
   record or path that no fixture ever provided. The strict change exposes
   that dependency. The failing tests are the detection working, and the
   divergence between the login host and CI is the proof that an ambient
   resource stood in for the missing stub.

2. **Explain the host divergence before you edit anything.** The same commit
   passing on a shared host and failing in CI means the host supplied the
   seam's answer (an existing record, path, or permission) and CI has no such
   ambient state. Find the exact resolution point in the production code; that
   point is the seam the fixtures must bind.

3. **Fix the fixtures, not the check.** In the fixture setup, publish one
   valid artifact in a temporary administrative root, and bind the resolver or
   path seam to that root so the strict pre-check resolves it without host
   state. Keep the production refusal unchanged. Every existing test keeps its
   meaning: it exercises the same code with an explicitly provided artifact
   instead of an ambient one.

4. **Pin the new refusal with a focused test.** Add one test that presents an
   invalid or missing artifact and asserts the refusal result and its message.
   Without this test, a later refactor can silently return the check to
   warn-and-continue, and no test would notice.

5. **Re-verify in both places.** The repaired tests must pass in CI, and the
   pinning test must fail if the refusal is loosened. A login-host-only pass
   proves nothing here; the seam is exactly the thing the login host resolves
   implicitly.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Trusted the login-host run | Read the green login-host run as proof that the strictness change was safe | The real host resolved the newly strict seam from ambient state; CI could not, and failed deterministically | A host that resolves a seam in production code cannot validate fixtures that never stub it |
| Considered loosening the check | Weighed making the new refusal conditional to keep the old fixtures green | The refusal was the requested change; a conditional refusal deletes the protection and re-hides the dependency | Keep the refusal strict and bind the seam in the fixtures |
| Considered deleting the failing tests | Weighed removing the tests that failed after the strictness change | They cover unrelated behavior; their only defect was the missing stub | Repair the fixture, keep the coverage, and pin the refusal separately |

## Results & Parameters

### Configuration

```yaml
strictness_change:
  production_check: warn-and-continue -> refuse   # keep this
  fixture_repair:
    - publish a valid artifact under a temporary admin root
    - bind the resolver or path seam to that root
    - no production-code edits for the fixtures' sake
  pinning_test:
    input: invalid or missing artifact
    assert: the refusal result and its message
  reverify: CI green for repaired fixtures and the pinning test
```

### Expected Output

- The newly strict check stays strict in production code.
- Every previously failing test passes in CI with a fixture-provided artifact.
- One focused test fails when the refusal is removed or loosened.
- The host divergence has a named cause: the ambient resource that the login host supplied.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A private deployment system with lane and context pre-checks | A lane/context pre-check changed from warn-and-continue to refuse | Existing tests failed in CI and passed on a shared login host; fixtures then published a valid artifact under a temporary admin root and bound the resolver seam, and a focused test pinned the refusal. See the [notes](strict-pre-check-breaks-unstubbed-fixtures.notes.md). |

## References

- [table-to-manifest-fail-open-validation](table-to-manifest-fail-open-validation.md) — keeping refusals when policy tables become data; the same refusal-first principle at a data boundary.
- [ci-transient-flake-and-environment-failures](ci-transient-flake-and-environment-failures.md) — owns flaky and host-dependent failures on unchanged code; this entry owns deterministic failures after an intentional strictness change.
- [testing-env-gated-skip-fail-installed-cli-lane](testing-env-gated-skip-fail-installed-cli-lane.md) — the mirror trap: an environment that resolves too much silently removes coverage.
- [runtime-component-checks-degrade-not-stop](runtime-component-checks-degrade-not-stop.md) — where a check may stop a running component; the launch-time refusal rules that stay.
