---
name: python-dynamic-loader-path-cleanup
description: "Make temporary `sys.path` mutation cleanup idempotent in a dynamic Python loader. Use when a loader inserts a module directory into `sys.path`, executes the module, and removes the entry in `finally`, especially when a meta-path finder or a nested importer can remove or normalize the same path."
category: architecture
date: 2026-11-29
version: "1.0.0"
user-invocable: false
tags:
  - python
  - importlib
  - sys-path
  - dynamic-import
  - cleanup
  - meta-path
  - idempotent
  - loader
---

# Python Dynamic Loader Path Cleanup

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-29 |
| **Objective** | Stop a successful dynamic module load from failing in path cleanup. Keep a pre-existing import path intact. |
| **Outcome** | Operational. |

## When to Use

Use this skill when all of these conditions are true:

- A loader loads a Python file with `importlib.util.spec_from_file_location` or a similar mechanism.
- The loaded module imports a sibling module from its own directory.
- The loader temporarily inserts the file's parent directory into `sys.path`.
- The loader removes that directory in a `finally` block.
- A meta-path finder, a custom importer, or the loaded module can remove, replace, or normalize a `sys.path` entry during execution.

Typical symptoms:

- `ValueError: list.remove(x): x not in list` after the module code completed.
- A successful import appears to fail.
- A directory that was already on `sys.path` disappears after the load.

Also use this skill when you review a loader that changes global import state.

## Verified Workflow

### Quick Reference

Track ownership of the path mutation. Remove only the entry that this loader inserted and that is still present.

```python
sibling = str(source.parent)
inserted = sibling not in sys.path
if inserted:
    sys.path.insert(0, sibling)
try:
    specification.loader.exec_module(module)
finally:
    if inserted and sibling in sys.path:
        sys.path.remove(sibling)
```

### Suggested Approach

1. **Prefer no global mutation.** Use a bundle-scoped meta-path finder or another import strategy that does not change `sys.path`. If a global change is necessary, the loader owns that change.
2. **Record ownership before the change.** Set `inserted = sibling not in sys.path`. Do not insert a duplicate entry when the path is already present.
3. **Insert only when absent.** This keeps the pre-call path list as the reference state.
4. **Remove only your own entry.** In `finally`, test `inserted and sibling in sys.path`. A nested finder can remove the entry first. That removal is not a loader failure.
5. **Do not swallow the error.** A broad `except ValueError: pass` hides unrelated `list.remove` defects. Use the explicit ownership test.
6. **Add a nested-removal test.** Write a temporary module that removes its own parent from `sys.path` during execution. Assert that the loader returns the module and that `sys.path` equals the pre-call list.
7. **Add a pre-existing-path test.** Put the sibling path on `sys.path` before the load. Assert that the loader does not duplicate it and does not remove it.
8. **Restore test state.** Use `monkeypatch` to replace `sys.path` for each test. A process-global path list can leak between tests.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | --------------- |
| 1 | Remove the inserted path unconditionally in `finally`. | A nested importer removed the same path during `exec_module`, so `sys.path.remove` raised `ValueError: list.remove(x): x not in list` after the module had loaded. | The loader must tolerate a nested actor that removes the path. |
| 2 | Guard with `if sibling in sys.path: sys.path.remove(sibling)` only. | If the path was already present before the loader inserted a duplicate, and the nested importer removed one copy, the guard removed the pre-existing copy. | Test ownership, not only current presence. |
| 3 | Keep a second loader that has the old unconditional cleanup. | The call site still failed because the second loader performed the same unsafe removal. | Use the tolerant loader at every call site that executes under the nested importer. |
| 4 | Catch `ValueError` around the whole load. | The catch also hides unrelated list-removal defects and can return a partially initialized module. | Make the cleanup condition explicit. |

## Results & Parameters

### Configuration

Use this cleanup contract for each temporary path insertion:

```python
inserted = path not in sys.path
if inserted:
    sys.path.insert(0, path)
try:
    run_module()
finally:
    if inserted and path in sys.path:
        sys.path.remove(path)
```

### Expected Output

- The loader returns the loaded module.
- `sys.path` equals the pre-call list.
- A nested removal does not raise an exception.
- A pre-existing path remains exactly once.
- A focused test fails with `ValueError` when the ownership guard is removed.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A sealed Python execution bundle | Dynamic module loader executed under a bundle-scoped meta-path importer | Focused unit tests passed. A one-GPU debug run reached the next validation stage after the repair. |

## References

- [Python `sys.path` documentation](https://docs.python.org/3/library/sys.html#sys.path)
- [`importlib.util.spec_from_file_location`](https://docs.python.org/3/library/importlib.html#importlib.util.spec_from_file_location)
- [Testing dynamic import `sys.path` resolution](testing-dynamic-import-sys-path-resolution.md)