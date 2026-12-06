---
name: pytest-autouse-fixture-monkeypatch-undo
license: BSD-3-Clause
description: "Keep an autouse fixture's monkeypatch patches active when a test removes one temporary patch; scope the temporary patch with monkeypatch.context instead of calling monkeypatch.undo."
category: testing
date: 2026-12-04
version: "1.0.0"
user-invocable: false
tags:
  - pytest
  - monkeypatch
  - fixtures
  - autouse
  - test-isolation
---
# pytest-autouse-fixture-monkeypatch-undo

A test that receives the function-scoped `monkeypatch` fixture shares that instance with every autouse fixture that patched through it. A call to `monkeypatch.undo()` therefore removes the autouse patches too. The test then runs against the real host lookup and fails only where the host lacks the resource, such as a service account or group.

## Overview

| Date | Objective | Outcome |
| ------ | --------- | ------- |
| 2026-12-04 | Keep an autouse identity patch active when a test injects a temporary failure | The test passes on a host without the real group; `monkeypatch.context()` scopes only the temporary patch |

## When to Use

- A test uses the function-scoped `monkeypatch` fixture.
- An autouse fixture patches a process-wide lookup, such as a group, user, clock, or environment value, through the same fixture instance.
- The test calls `monkeypatch.undo()` to clear one injected failure before its final assertions.
- The test passes on a developer host but fails in CI with a host-environment error after the undo.

## Verified Workflow

### Quick Reference

```python
def test_the_second_publish_reports_the_refusal(monkeypatch):
    with monkeypatch.context() as patch:
        patch.setattr(module, "publish", fail_once)
        run_the_first_attempt()
    run_the_second_attempt()  # autouse fixture patches are still active
```

### Suggested Approach

1. Find each `monkeypatch.undo()` call in the test.
2. Identify the one temporary patch that the test injects and removes.
3. Replace the undo with a `with monkeypatch.context() as patch:` block around only that temporary `setattr`.
4. Keep the autouse fixture patches outside the block. They stay active for the whole test.
5. Run the test on a host that lacks the real resource, or remove the autouse stub, and confirm the test still passes.
6. Run the full module.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| 1 | Call `monkeypatch.undo()` after the injected failure | It reverts all patches on the shared instance, including the autouse fixture patches | Undo applies to the whole instance, not one call |
| 2 | Create a second `MonkeyPatch` object for the autouse fixture | The autouse fixture still registers on the injected instance | Fix the call site, not the fixture |
| 3 | Re-apply the autouse patch at the end of the test | It duplicates fixture logic and hides the isolation defect | Scope the temporary patch instead |

## Results & Parameters

### Configuration

- pytest with the function-scoped `monkeypatch` fixture.
- An autouse fixture that patches a host lookup, such as a group or user name.
- A test that injects one failure and then retries the operation.

### Expected Output

- The temporary patch is gone after the block.
- The autouse patch remains active.
- The test passes without host-specific setup.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A service repository | CI test shard | The test failed only on a runner without the host group; scoping the failure patch made it pass in both environments |

## References

- pytest monkeypatch documentation: https://docs.pytest.org/en/stable/how-to/monkeypatch.html