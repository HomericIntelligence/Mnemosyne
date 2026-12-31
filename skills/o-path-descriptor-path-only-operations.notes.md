# O_PATH Descriptor Path-Only Operations — Notes

Privacy-safe supporting evidence for the main skill. Source: a Python service
session in late 2026. Internal repository names, issue identifiers, and host
paths are removed.

## Failure mechanism

A cross-principal transfer retained requester parent directories with:

```python
descriptor = os.open(path.parent, os.O_PATH | os.O_DIRECTORY | os.O_NOFOLLOW)
```

The same descriptor served safe relative operations: open a child with `dir_fd`,
unlink by name, and compare `fstat` identity. The first version also called
`os.fsync(parent_fd)` in three places:

- after writing the transfer placeholder;
- after unlinking the placeholder on a failure path;
- after unlinking the request record during retirement.

Linux returned `EBADF` for these calls. The file `fsync` on the destination
regular descriptor succeeded. The transfer and retirement paths therefore failed
after the data was already written.

Local development used a non-Linux host. The test bridge defined `os.O_PATH` as
a numeric constant when the host lacked it:

```python
if not hasattr(os, "O_PATH"):
    monkeypatch.setattr(os, "O_PATH", 0o10000000, raising=False)
```

The host `open(2)` ignored the unknown bit. Recorded open flags still contained
the fake `O_PATH` bit, so tests that check flag propagation passed. The bridge
did not reproduce Linux path-only restrictions, and `os.fsync` on the resulting
descriptor succeeded locally.

## Fix

- Remove `os.fsync` on the `O_PATH` parent descriptors in the success, unlink,
  and retirement paths.
- Keep `os.fsync(destination_fd)` on the regular file descriptor that holds the
  delivered bytes.
- Treat the requester as owner of the placeholder directory entry, and state
  this in a code comment at the removed sync site.
- Re-run the transfer tests on Linux. The pull-request CI run passed after the
  fix.

## Verification evidence

Local focused tests passed before and after the change because the host shim
does not enforce Linux descriptor rules. Linux CI failed before the fix with
`EBADF` on the directory sync calls and passed after the fix.

## Generalization limits

- Evidence comes from Linux `O_PATH` descriptors used as retained directory
  handles. The rule also applies to `O_PATH` file descriptors: they are for path
  operations and descriptor metadata, not for read, write, or `fsync`.
- On some filesystems, directory `fsync` behavior differs. This lesson covers
  only the Linux `EBADF` rule for `O_PATH`, not storage-specific durability
  guarantees.
- A test that opens the parent without `O_PATH` or uses a real Linux runner does
  not need the extra guard, but still requires the mode classification.
