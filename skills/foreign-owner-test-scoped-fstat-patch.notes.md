# Notes: foreign-owner-test-scoped-fstat-patch

Supporting evidence for the main entry. One session, one test file, one unprivileged user.

## Session measurements

The handler read the ownership of the bundle directory and of the log file through `os.fstat`
on a descriptor that it opened with `dir_fd` and the no-follow flag. The test suite ran as one
non-root user and could not create an object of another owner.

| Attempt | Result |
| --- | --- |
| Wrapper calls `os.fstat(fd)` after `monkeypatch.setattr(handler.os, "fstat", wrapper)` | Both foreign-owner tests failed with `RecursionError: maximum recursion depth exceeded` before the handler reached its ownership check. |
| Wrapper calls a `real_fstat = os.fstat` value that was captured before the patch | The unit test file passed 74 tests, including the refusal tests for the directory and for the log file. |

## Mechanism

`handler.os` is the `os` module object in `sys.modules`. `monkeypatch.setattr(handler.os,
"fstat", wrapper)` replaces the attribute that every importer of `os` sees. The `os.fstat`
call inside the wrapper therefore resolves to the wrapper. The local name `real_fstat` keeps
the original built-in function and bypasses the patched attribute.

The wrapper reads `(st_dev, st_ino)` from the real result. It returns the real result for
every other descriptor. It changes only field 4 (`st_uid`) of the descriptor under test, and
it builds the modified value with `os.stat_result(tuple(fields))`. A field list of 10 values
is accepted by `os.stat_result`; field index 4 is `st_uid`.

## Boundary

The technique proves the refusal branch of an ownership predicate. It does not prove that the
kernel denies an operation to a real foreign owner. A separate check for the success path of
a correctly owned object is still necessary.
