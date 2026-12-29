---
name: python-os-capability-probe-membership
description: "A Python capability probe for descriptor-relative operations must test set membership with the function object, not with its name, and must not require descriptor-native functions in os.supports_fd. Use when (1) a fail-closed platform probe rejects a supported POSIX host, (2) a probe tests 'open' in os.supports_dir_fd or os.fstat in os.supports_fd, (3) you review a guard for os.open(..., dir_fd=) or os.unlink(..., dir_fd=), or (4) you write a test that replaces a platform capability probe."
category: debugging
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - python
  - os
  - capability-probe
  - dir-fd
  - fail-closed
  - descriptors
  - posix
  - feature-detection
---

# Python os Capability Probe Membership

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Make a fail-closed Python capability probe report the real platform support for descriptor-relative filesystem operations. |
| **Outcome** | Successful. A host probe on Python 3.13 confirmed that name-string tests return False and that descriptor-native functions are absent from `os.supports_fd`. |

The `os.supports_dir_fd` and `os.supports_fd` sets hold function objects, not function
names. A test such as `"open" in os.supports_dir_fd` always returns `False`. The
`os.supports_fd` set lists path functions that can use an open descriptor in place of
the `path` argument. It does not list descriptor-native functions, for example
`os.fstat` and `os.fchmod`. Either test makes a fail-closed probe refuse a platform
that supports the operation.

## When to Use

- A fail-closed capability probe rejects a supported POSIX host.
- A probe tests a name string in `os.supports_dir_fd`, `os.supports_fd`, `os.supports_follow_symlinks`, or `os.supports_effective_ids`.
- A probe requires `os.fstat in os.supports_fd` or `os.fchmod in os.supports_fd`.
- You review a guard for `os.open(..., dir_fd=)`, `os.mkdir(..., dir_fd=)`, `os.unlink(..., dir_fd=)`, or `os.rmdir(..., dir_fd=)`.
- You write a test that replaces a capability probe to simulate a platform without descriptor-relative support.

Do not use this entry to select the fields of a same-object stat check or to set
directory modes. See [References](#references).

## Verified Workflow

### Quick Reference

```python
import os

# Membership uses the function object, not its name.
required = (os.open, os.mkdir, os.rmdir, os.unlink)
missing = [function.__name__ for function in required if function not in os.supports_dir_fd]

# os.fstat and os.fchmod take a descriptor only. Do not test them in os.supports_fd.
supported = (
    os.name == "posix"
    and not missing
    and hasattr(os, "O_DIRECTORY")
    and hasattr(os, "O_NOFOLLOW")
)

if not supported:
    raise RuntimeError("descriptor-relative filesystem operations are unavailable")
```

### Suggested Approach

1. **Test membership with the function object.** Use `os.open in os.supports_dir_fd`.
   Use the same form for `os.mkdir`, `os.rmdir`, and `os.unlink`. Do not use a string
   name.
2. **Test only functions that take a path.** `os.supports_fd` lists path functions
   that also accept an open descriptor for `path`. `os.fstat` and `os.fchmod` take
   only a descriptor. The set does not list them.
3. **Check the open flags with `hasattr`.** `os.O_DIRECTORY` and `os.O_NOFOLLOW` are
   attributes. The sets do not contain them. Use `hasattr(os, "O_DIRECTORY")`.
4. **Keep the probe fail closed.** Raise at the entry point when an item is absent.
   Do not continue with a weaker path check.
5. **Keep the probe in a separate function.** The entry point calls the probe before
   it uses `dir_fd=`. A test can replace the probe function to simulate an
   unsupported platform.
6. **Use `function.__name__` for the diagnostic only.** After the membership test,
   the name gives a readable value for the error message.
7. **Confirm the probe on the host.** Compare the name-string result with the
   function-object result:

   ```bash
   python3 - <<'PY'
   import os
   print("open by name:", "open" in os.supports_dir_fd)       # False on every host
   print("open object:", os.open in os.supports_dir_fd)       # True on a POSIX host
   print("fstat in supports_fd:", os.fstat in os.supports_fd) # False: no path parameter
   PY
   ```

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Test the sets with function names | `"open" in os.supports_dir_fd`, `"mkdir" in os.supports_dir_fd`, `"rmdir" in os.supports_dir_fd`, and `"unlink" in os.supports_dir_fd` | All four tests returned `False` on a POSIX host that supports all four operations | The sets hold function objects. Test `os.open in os.supports_dir_fd`. |
| Add descriptor-native functions to the requires-fd probe | `os.fstat in os.supports_fd` and `os.fchmod in os.supports_fd` | Both tests returned `False`. `os.supports_fd` lists path functions that accept a descriptor for `path` | Do not test `os.fstat` or `os.fchmod` in `os.supports_fd`. They accept only a descriptor. |

## Results & Parameters

### Configuration

```python
import os

REQUIRED_DIR_FD_FUNCTIONS = (os.open, os.mkdir, os.rmdir, os.unlink)
REQUIRED_FLAGS = ("O_DIRECTORY", "O_NOFOLLOW")


def descriptor_relative_operations_supported() -> bool:
    """Return True when the platform can anchor operations on a directory descriptor."""
    missing_functions = [
        function.__name__
        for function in REQUIRED_DIR_FD_FUNCTIONS
        if function not in os.supports_dir_fd
    ]
    missing_flags = [name for name in REQUIRED_FLAGS if not hasattr(os, name)]
    return os.name == "posix" and not missing_functions and not missing_flags
```

### Expected Output

- On a supported POSIX host, `descriptor_relative_operations_supported()` returns
  `True`. Each required function object is in `os.supports_dir_fd`.
- `"open" in os.supports_dir_fd` returns `False` on the same host. This result shows
  the defect in a name-string test.
- `os.fstat in os.supports_fd` returns `False` on the same host. `os.fstat` is not a
  path function.
- On a platform without one of the required items, the probe returns `False` and the
  entry point raises.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A Python repository | Python 3.13.12, Linux host, read-only host probe | Compared name-string and function-object membership for `open`, `mkdir`, `rmdir`, `unlink`, and `stat` in `os.supports_dir_fd`, and `fstat`, `fchmod`, `stat`, and `open` in `os.supports_fd`. See [notes](python-os-capability-probe-membership.notes.md). |

## References

- [Python `os` — `os.supports_dir_fd`](https://docs.python.org/3/library/os.html#os.supports_dir_fd)
- [Python `os` — `os.supports_fd`](https://docs.python.org/3/library/os.html#os.supports_fd)
- [Python `os` — `os.open`](https://docs.python.org/3/library/os.html#os.open)
- [directory-identity-check-stable-stat-fields](directory-identity-check-stable-stat-fields.md) — stable stat fields for a same-object identity check.
- [publish-anchor-files-fully-configured](publish-anchor-files-fully-configured.md) — mode and owner of a file created with an exclusive open.
