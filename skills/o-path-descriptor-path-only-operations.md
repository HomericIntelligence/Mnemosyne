---
name: o-path-descriptor-path-only-operations
description: "Keep Linux O_PATH descriptors to path-resolution operations only. Use when (1) a retained parent directory descriptor is opened with os.O_PATH for openat, unlinkat, or identity checks and then passed to fsync, read, or write, (2) a transfer or cleanup path fails on Linux with EBADF after local non-Linux tests pass through an O_PATH test shim, or (3) you design directory-entry durability for a non-listable parent."
category: debugging
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [o-path, fsync, ebadf, file-descriptor, linux, host-shim, durability, non-listable-directory]
---

# Path-Only Descriptors Reject File I/O and fsync

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Keep Linux path-only descriptors for relative path operations, and choose a valid durability barrier without making a non-listable directory readable. |
| **Outcome** | Successful. A transfer service removed `fsync` calls on retained `O_PATH` parent descriptors and kept `fsync` on the delivered file descriptor. Linux CI then completed the transfer and retirement paths. |

On Linux, a descriptor opened with `O_PATH` refers to a path, not to an open file description for I/O. Operations such as `read`, `write`, and `fsync` fail with `EBADF`. The descriptor remains valid as `dir_fd` for `openat`, `unlinkat`, `stat`, and for descriptor-based identity checks.

A host test bridge can hide this rule. On a non-Linux host, tests often set `os.O_PATH` to a numeric constant and let the host `open(2)` ignore it. The flag stays visible in recorded calls, but the host kernel does not apply Linux path-only semantics. Local tests pass; Linux CI fails.

## When to Use

- A retained directory descriptor uses `os.O_PATH` for relative opens, unlinks, or identity validation, and the code also calls `os.fsync` or another I/O operation on it.
- A publish, unlink, or cleanup path fails only on Linux with `EBADF` or "Bad file descriptor".
- Local tests pass through a platform shim for `os.O_PATH`, and the change has not run on Linux.
- A non-listable parent must keep its access mode, but the design also requires directory-entry durability.

## Verified Workflow

### Quick Reference

```python
parent_fd = os.open(parent, os.O_PATH | os.O_DIRECTORY | os.O_NOFOLLOW)
child_fd = os.open(name, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600, dir_fd=parent_fd)

try:
    write_all(child_fd, data)
    os.fsync(child_fd)          # File durability: valid on a writable fd.
    # Do not call os.fsync(parent_fd): Linux returns EBADF for O_PATH.
finally:
    os.close(child_fd)
    os.close(parent_fd)
```

Rule: an `os.O_PATH` descriptor supports path operations, not data or durability operations.

### Suggested Approach

1. Classify each descriptor by its open mode. Keep `O_PATH` descriptors for `*at` path operations (`openat`, `unlinkat`, `renameat`), `fstat`, and exact inode comparisons. Use a readable or writable descriptor for `read`, `write`, and `fsync`.
2. Make file bytes durable on the file descriptor that wrote them. Call `os.fsync` on the regular file before you close it. This step stays valid when the parent is `O_PATH`.
3. Decide directory-entry durability separately. Directory `fsync` requires a directory descriptor that the kernel can sync, such as `O_RDONLY | O_DIRECTORY`. Use that mode only when directory listing is permitted. For a non-listable requester-owned directory, omit the directory `fsync` and state that the entry owner is responsible for the directory entry, or move the publish to a directory where a readable directory descriptor is allowed.
4. Remove `os.fsync` calls on every `O_PATH` descriptor, including paths that run only on cleanup or retirement. Search the whole file for `O_PATH` and `fsync` pairs; a rare cleanup path can fail as easily as the success path.
5. Treat a non-Linux host shim as a flag-visibility test, not a kernel-semantics test. Verify the change on Linux, or add a test that refuses `fsync` (and other I/O) when the descriptor is path-only. Do not claim that local passes through the shim prove Linux descriptor behavior.

Completion evidence: Linux execution completes the success, unlink, and retirement paths, and line-by-line review shows no I/O call on an `O_PATH` descriptor.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ------- | ------- | ------- |
| Sync the retained parent after a child write or unlink | Called `os.fsync(parent_fd)` after writing a placeholder and after unlinking it, for directory-entry durability | Linux rejects `fsync` on an `O_PATH` descriptor with `EBADF`; the transfer and retirement paths failed on Linux runners | Keep `O_PATH` for path operations. Sync the file descriptor for bytes; directory sync needs a syncable directory descriptor |
| Trust local green tests through a host bridge | A non-Linux test fixture defined `os.O_PATH` as a constant so opens carried the bit | The host `open(2)` ignored the bit and allowed `fsync`, so the test checked flag propagation and not Linux descriptor semantics | A platform flag shim does not emulate kernel restrictions. Verify path-only operations on Linux or with an explicit guard |

## Results & Parameters

### Configuration

```text
Path-only descriptor (O_PATH):
  allowed: openat/open/unlinkat with dir_fd, renameat, fstat, inode identity check
  rejected with EBADF: fsync, read, write

Durability plan:
  file bytes          -> os.fsync(file_fd)
  listable parent     -> os.fsync(readable_directory_fd)
  non-listable parent -> omit directory fsync; keep file fsync; document owner
```

### Expected Output

- Linux completes the write and cleanup paths without `EBADF`.
- The delivered file is synced on its regular file descriptor.
- No `fsync` call receives an `O_PATH` descriptor.
- Local non-Linux runs do not hide a path-only I/O fault.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A private deployment service | Cross-principal seed-transfer rendezvous on Linux CI | Local host-suite runs passed with the platform shim; Linux CI exposed `EBADF`. After removal of directory `fsync` on `O_PATH` parents and retention of file `fsync`, Linux CI passed. See [notes](o-path-descriptor-path-only-operations.notes.md). |

## References

- [Linux `open(2)` — O_PATH](https://man7.org/linux/man-pages/man2/open.2.html) — path-only descriptor semantics.
- [Linux `fsync(2)`](https://man7.org/linux/man-pages/man2/fsync.2.html) — `EBADF` for a descriptor that does not refer to an open file.
- [concurrent-reader-observes-half-configured-artifact](concurrent-reader-observes-half-configured-artifact.md) — atomic publish with file and directory `fsync`; this entry adds the descriptor-mode precondition.
- [publish-anchor-files-fully-configured](publish-anchor-files-fully-configured.md) — publish a fully configured temporary file by rename.
