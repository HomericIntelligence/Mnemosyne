---
name: test-deadline-false-failure-on-slow-storage
license: BSD-3-Clause
description: "Diagnose a test failure that comes from a wall-clock wait in the test fixture on slow shared storage, not from the change under test. Use when: (1) a subprocess-based test fails with a wait or marker timeout only on one machine, (2) the same test file fails on an unmodified target branch, (3) a proposed host precondition was named as the cause without measurement, (4) a test module mixes a shared default wait with explicit per-call shorter waits."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: unverified
tags:
  - testing
  - timeout
  - fixture
  - shared-storage
  - false-failure
  - diagnosis
---

# Test Deadline False Failure on Slow Storage

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Separate a test fixture's wall-clock deadline from a code defect when a slow host expires the wait. |
| **Outcome** | Operational. The procedure was proven on one host with a subprocess test module. |
| **Verification** | unverified. Evidence is one local diagnosis; the full module did not finish under the scaled waits. |

## When to Use

- A subprocess-based test fails with a timeout-shaped message (`condition did not become true`,
  `did not publish its marker`, `timed out`) only on one host.
- Tests pass in CI and fail locally in a module that waits for a process to start or to publish a
  file.
- The same failure set appears on the unmodified target branch.
- A lane or a colleague names a host precondition (directory mode, owner, mount type) as the
  cause without a controlled measurement.
- The test module has one shared default wait plus explicit per-call shorter waits.

## Verified Workflow

### Quick Reference

```text
1. Reproduce on the unmodified target branch and record the count.
2. Read the failure text. A wait or deadline message is not a contract assertion.
3. List every time bound: shared defaults and explicit per-call overrides.
4. Control each claimed precondition with one variable and re-run.
5. Measure the real step duration and compare it to the declared bound.
6. In a scratch copy, raise ONLY the time bounds. Keep all assertions unchanged.
7. If the tests pass, record the measured duration and the scaled bounds. Do not commit the
   scaling unless the repository policy allows it.
```

### Suggested Approach

1. **Baseline on the unmodified branch first.** Run the same test ids without the change. An equal
   count or an equal message set means a pre-existing condition or a host condition, not a
   regression.
2. **Classify the failure text.** A wait or a deadline message comes from a time bound. A contract
   failure names an expected value and an observed value.
3. **Find every time bound.** A helper default does not cover a caller that passes an explicit
   bound. Enumerate them with `grep -nE "timeout|deadline|wait_for" <test-file>`. In the observed
   case, raising only the default changed 28 failures to 13; the other 13 passed explicit short
   bounds.
4. **Control a claimed precondition.** When another agent names a precondition, change only that
   variable and compare the count. In the observed case, a private 0700 ancestor directory replaced
   the reported 0775 ancestor and the same 28 tests failed. The directory mode was not the cause.
5. **Measure the real step duration.** Time one test that reaches the wait. In the observed case,
   the subprocess start took about 74 s and the fixture wait was 30 s.
6. **Prove the deadline in a scratch copy.** Raise only the wait bounds in the test file. Use
   maximum wait values; change no production code and no assertion. Run the failing test ids
   again. If they pass, the deadline was the cause.
7. **Do not commit a timeout increase as part of a reviewed change.** Report the host limit with
   the numbers: baseline count, count after scaling, measured duration, and the bound used. Commit
   a test-timeout change only when it is the requested work.

### What to Record

- The baseline command and its result on the unmodified target branch.
- Every deadline value found, both default and explicit.
- The result of the controlled precondition.
- The measured duration and the declared bound.
- The scaled run command and its result. State any partial coverage.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Accepted a named precondition without controlling it | Moved the test working tree below a private 0700 directory after another lane reported unsafe 0775 ancestor bits | The same 28 tests failed in the private directory | A plausible precondition is a hypothesis. Change only that variable and compare counts before deeper work. |
| Raised only the fixture default wait | Changed the shared default wait from 30 s to 180 s | 13 tests still failed because they pass explicit 10 s and 30 s bounds | Find both the helper default and every explicit per-call bound. |
| Treated local timeout failures as a contract regression | Began to edit test assertions to the new behavior | On the unmodified branch the same tests failed with the same timeout messages | Run the unmodified target branch before you attribute failures to the change. |

## Results & Parameters

### Configuration

```bash
# 1. Baseline on the unmodified target branch
git switch --detach origin/main
uv run pytest -q <test-module> -p no:cacheprovider

# 2. Enumerate every wait bound
grep -nE "timeout_s|deadline|wait_for" <test-module>

# 3. Measure one waited step
time uv run pytest -q <test-module>::<test-id> -p no:cacheprovider
```

| Parameter | Observed value | Meaning |
| --------- | -------------- | ------- |
| Baseline failures | 28 failed, 27 passed | Module state with a 30 s default wait on the slow host |
| Default wait raised only | 13 failed, 42 passed | Explicit shorter waits still expired |
| Measured subprocess start | About 74 s | Start to reload marker file |
| Scaled waits that passed | 180 s default, 90 s to 120 s explicit | Sample tests passed without assertion change |
| Assertion changes | None | The contract did not change |

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A subprocess-based lifecycle test module | Local shared-storage test host | Measured start duration and scaled waits for sample tests. The full module did not finish under the scaled waits, so coverage is partial. See notes for the limits. |
