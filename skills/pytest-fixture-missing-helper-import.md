---
name: pytest-fixture-missing-helper-import
description: "Diagnose a pytest setup error `fixture '<fixture>' not found` when a shared helper defines the fixture, and another test module imports or re-exports it. Use when a targeted pytest file errors before its test body runs, and the fixture is absent from that module's fixture list."
category: testing
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - pytest
  - fixture
  - conftest
  - import-scope
  - setup-error
  - test-selection
  - failure-classification
---

# Pytest Fixture Missing from the Requesting Module

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Classify and repair a missing pytest fixture caused by module-local fixture discovery, without reporting unexecuted test bodies as current-code or peer-code failures. |
| **Outcome** | Operational. The failure is traced to fixture registration during setup; the repair imports the fixture into the requesting test module or registers it in `conftest.py` for the intended scope. |

Pytest resolves a requested fixture from the requesting test module's namespace and from
applicable `conftest.py` files. A fixture imported into one test module is available in that module,
not in every selected test module. If another module defines or imports the fixture, a repository
search finds the fixture, but the failing module can still report that the fixture does not exist.

## When to Use

- Pytest reports `fixture '<fixture>' not found` during setup for one test module.
- The fixture definition exists in a shared helper module or in another test module.
- Another test module imports or re-exports the fixture, so a broad search shows both a definition and a consumer.
- A targeted run selects the failing module without selecting the module that imports the fixture.
- You must classify setup errors before deciding whether product code or earlier-release peer code failed.

## Verified Workflow

### Quick Reference

```text
Setup error: fixture '<fixture>' not found
  -> Confirm that the test body did not execute.
  -> Find the fixture definition in test modules, helpers, and conftest.py files.
  -> Inspect imports in the failing test module and its ancestor conftest.py files.
  -> Import the fixture into the requesting module, or register it in the correct conftest.py.
  -> Re-run the exact affected test file or selection.
```

```python
# shared helper module
import pytest

@pytest.fixture
def shared_tree():
    ...

# one test module: this import registers shared_tree for this module
from <shared-helper-module> import shared_tree

# another test module: shared_tree is not in its namespace without an import
def test_use_shared_tree(shared_tree):  # setup error: fixture 'shared_tree' not found
    ...
```

### Suggested Approach

1. **Read the error as a setup failure.** Pytest reports `fixture '<fixture>' not found` before
   it runs the test body. The body did not execute. Do not classify this error as a failing
   assertion, a current-code defect, or an earlier-release peer-code defect. Pair or compatibility
   code did not run for those cases.
2. **Find the fixture definition and its owner.** Search for the decorator and fixture name across
   test modules, shared helper modules, and `conftest.py` files. Record the scope where pytest can
   see it, such as a session-scoped fixture in a helper module.
3. **Check fixture visibility from the failing module.** Read the top-level imports of the failing
   test module and the nearest `conftest.py` files that apply to it. A fixture imported into a
   sibling test module stays in that sibling's namespace. Selecting the sibling module does not
   make the fixture a global plugin or a `conftest.py` fixture.
4. **Repair the fixture boundary.** For one test module, import the fixture into that module. For
   a directory subtree, import the fixture into the applicable `conftest.py`, or move its
   definition there when that ownership is correct. Do not duplicate the fixture implementation or
   replace the parameter with a fake value only to remove the error.
5. **Re-run the exact selection and separate later failures.** After setup succeeds, new failures
   can be assertion or peer-code failures. Classify those failures from their own trace. If the
   task is read-only, report the fixture-related setup errors and state that the affected cases did
   not execute.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Expected a sibling module's import to make the fixture global | Found the fixture imported and re-exported in another test module and treated it as available to the selected module | The import registered the fixture only in that sibling module's namespace | Import the fixture into each requesting module or register it in `conftest.py` for the intended scope |
| Concluded that the fixture definition was absent | Found the fixture definition only after searching shared helpers outside the failing test module | The failing module had no local import, so pytest never added the fixture to its fixture list | Check definition, module import, and `conftest.py` registration before changing code |
| Reported setup-errored compatibility cases as peer-code failures | Targeted run had passing tests and several errors for cases that used earlier-release peer code | Setup failed before the test body or peer probe subprocess ran | Classify the error as fixture-related and report those peer cases as unexecuted |

## Results & Parameters

### Configuration

```text
Failure point:        pytest setup, before test body execution
Diagnostic:           fixture '<fixture>' not found
Definition search:    @pytest.fixture in test modules, shared helpers, and conftest.py
Visibility check:     failing module top-level imports and ancestor conftest.py files
Module-local repair:  from <helper-module> import <fixture>
Shared repair:        import the fixture in the applicable conftest.py
Classification:       fixture-related setup error; test body did not execute
```

### Expected Output

- Pytest resolves the fixture for the requesting module, and setup completes.
- The test body runs only after fixture resolution succeeds.
- Failures after setup are classified separately from the fixture error.
- A read-only report gives the passing count, the setup-error count, and states that setup-errored cases did not execute.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A Python project that uses pytest | Targeted multi-file run with a helper-defined session fixture | 69 tests passed and 12 parameterized cases errored during setup. The fixture existed in a shared helper and was imported by another module, but not by the failing module. See [notes](pytest-fixture-missing-helper-import.notes.md). |

## References

- [Pytest fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html) — fixture discovery and scope rules
- [pytest-patch-decorator-to-shared-fixture-conversion.md](pytest-patch-decorator-to-shared-fixture-conversion.md) — other causes of `fixture '<name>' not found`, such as leftover `@patch` decorators changing argument order
- [pytest-configuration-discovery-and-ci-pitfalls.md](pytest-configuration-discovery-and-ci-pitfalls.md) — collection, runner, and configuration boundaries
