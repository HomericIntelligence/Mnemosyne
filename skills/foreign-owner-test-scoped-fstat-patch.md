---
name: foreign-owner-test-scoped-fstat-patch
license: BSD-3-Clause
description: "Prove a fail-closed ownership refusal without root by patching the descriptor stat for one inode. Use when (1) a handler accepts an object only when st_uid equals the effective user and reads ownership with os.fstat on a descriptor that it opened itself, (2) the test cannot chown the object to another owner, or (3) a test patch of os.fstat through a module os attribute raises RecursionError."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - testing
  - pytest
  - monkeypatch
  - os-fstat
  - st-uid
  - foreign-owner
  - test-double
  - recursion
  - descriptor
  - fail-closed
---

# Prove a Foreign-Owner Refusal with a Scoped `fstat` Patch

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Prove that a fail-closed handler refuses an object owned by another user, without root and without a change to an unrelated descriptor. |
| **Outcome** | Successful. The refusal tests ran as an unprivileged user. The patch changed only the exact device and inode under test. |

## When to Use

- A fail-closed handler accepts an existing directory or file only when `st_uid` equals `os.geteuid()`. The handler reads ownership from `os.fstat` on a descriptor that it opened itself.
- The test must show the refusal case, and the test user cannot `chown` an object to another owner.
- A test patch of `module.os.fstat` raises `RecursionError: maximum recursion depth exceeded`.

## Verified Workflow

### Quick Reference

```python
real_fstat = os.fstat  # Capture the original before the patch.

def foreign_owner_fstat(identity: tuple[int, int]):
    def wrapper(fd: int) -> os.stat_result:
        real = real_fstat(fd)
        if (real.st_dev, real.st_ino) != identity:
            return real
        fields = list(real)
        fields[4] = fields[4] + 1  # st_uid
        return os.stat_result(tuple(fields))
    return wrapper

stat = target.stat()
monkeypatch.setattr(handler.os, "fstat", foreign_owner_fstat((stat.st_dev, stat.st_ino)))
```

### Suggested Approach

1. **Capture the original function before the patch.** A module that runs `import os` holds the same `os` module object as the test. `monkeypatch.setattr(handler.os, "fstat", wrapper)` therefore replaces `os.fstat` for the handler and for the wrapper. A wrapper that calls `os.fstat(fd)` calls itself and raises `RecursionError`. Bind `real_fstat = os.fstat` before the patch, and call `real_fstat` inside the wrapper.
2. **Limit the substitution to one object.** Record `(st_dev, st_ino)` for the object under test. In the wrapper, return the real result when the pair does not match. The handler then reads the real ownership of every other descriptor. The patch applies to the whole process while the test runs, so this filter also keeps the descriptors of the test tool unchanged.
3. **Build the result from the real fields.** `os.stat_result` accepts a sequence of 10 fields. Field index 4 is `st_uid`. Copy the real values with `list(real)`, add 1 to field 4, and construct `os.stat_result(tuple(fields))`. Add 1 and do not set `0`, so the case also works when the test user is root.
4. **Make one wrapper for each object.** A policy can cover more than one object, such as a directory, a data file, and a log file. Patch each object with its own identity. Do not make one wrapper that changes the owner of every descriptor.
5. **Assert the refusal and the absence of a side effect.** The handler must raise its refusal error. The directory must still contain no new file. The object must keep its original owner and mode.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Call `os.fstat` inside the wrapper after the patch | The test used `monkeypatch.setattr(handler.os, "fstat", wrapper)`. The wrapper called `os.fstat(fd)` to read the real result. | `handler.os` is the shared standard-library `os` module. The call resolved to the wrapper and raised `RecursionError` before the handler reached its ownership check. | Save the original attribute in a local name before the patch. Call that local name inside the wrapper. |

## Results & Parameters

### Configuration

```yaml
patch_target: module.os.fstat
identity_filter: (st_dev, st_ino) == object under test
changed_field: st_uid (+1)
result_type: os.stat_result(tuple(fields))
privilege_required: none
```

### Expected Output

- The handler raises its refusal error for the object under test.
- The test does not change the owner or the mode of any object.
- The refusal test fails if the handler does not compare `st_uid` with `os.geteuid()`.

## Verified On

| Project | Context | Details |
| --------- | ---------------- | --------------- |
| A Python core-dump handler test suite | Ownership refusal tests for a private bundle directory and a private log file | Two refusal tests passed after the wrapper captured the original `os.fstat`. The unmodified wrapper raised `RecursionError`. See [notes](./foreign-owner-test-scoped-fstat-patch.notes.md). |

## References

- [cross-principal-file-publish-cap-chown](cross-principal-file-publish-cap-chown.md) — the ownership boundary that this test proves.
- [testing-module-patch-target-after-extraction](testing-module-patch-target-after-extraction.md) — the rule for patches of a shared standard-library module object.
