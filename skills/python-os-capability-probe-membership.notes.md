# Notes: python-os-capability-probe-membership

Supporting evidence for [the main entry](python-os-capability-probe-membership.md).
The main entry holds the rule. These notes hold the raw probe output and the
documentation quotes.

## Host probe

Environment: Python 3.13.12, `os.name == "posix"`, Linux host. The probe is read-only.

Command:

```bash
python3 - <<'PY'
import os, sys
print("python:", sys.version.split()[0], "os.name:", os.name)
for name in ("open", "mkdir", "rmdir", "unlink", "stat"):
    fn = getattr(os, name)
    print(f"name-string {name!r} in supports_dir_fd -> {name in os.supports_dir_fd}; function os.{name} in supports_dir_fd -> {fn in os.supports_dir_fd}")
for name in ("stat", "fstat", "fchmod", "open"):
    fn = getattr(os, name)
    print(f"os.{name} in supports_fd -> {fn in os.supports_fd}; os.{name} in supports_dir_fd -> {fn in os.supports_dir_fd}")
print("O_DIRECTORY:", hasattr(os, "O_DIRECTORY"), "O_NOFOLLOW:", hasattr(os, "O_NOFOLLOW"))
PY
```

Output:

```text
python: 3.13.12 os.name: posix
name-string 'open' in supports_dir_fd -> False; function os.open in supports_dir_fd -> True
name-string 'mkdir' in supports_dir_fd -> False; function os.mkdir in supports_dir_fd -> True
name-string 'rmdir' in supports_dir_fd -> False; function os.rmdir in supports_dir_fd -> True
name-string 'unlink' in supports_dir_fd -> False; function os.unlink in supports_dir_fd -> True
name-string 'stat' in supports_dir_fd -> False; function os.stat in supports_dir_fd -> True
os.stat in supports_fd -> True; os.stat in supports_dir_fd -> True
os.fstat in supports_fd -> False; os.fstat in supports_dir_fd -> False
os.fchmod in supports_fd -> False; os.fchmod in supports_dir_fd -> False
os.open in supports_fd -> False; os.open in supports_dir_fd -> True
O_DIRECTORY: True O_NOFOLLOW: True
```

## Official documentation

The Python `os` documentation defines `os.supports_dir_fd` as "A set object
indicating which functions in the os module accept an open file descriptor for
their dir_fd parameter" and gives the example `os.stat in os.supports_dir_fd`.

The same documentation defines `os.supports_fd` as "A set object indicating which
functions in the os module permit specifying their path parameter as an open file
descriptor on the local platform" and gives the example
`os.chdir in os.supports_fd`. A function without a `path` parameter, for example
`os.fstat`, cannot be in `os.supports_fd`.

Both sets exist since Python 3.3.

## Boundary and limits

- The probe is a read-only host check. It does not run a fail-closed guard and it
  does not run a negative platform test.
- The probe measured one Python 3.13 build on one Linux host. The documented
  contract of the two sets is the general evidence.
- The probe does not cover `os.supports_follow_symlinks` or
  `os.supports_effective_ids`. They use the same function-object membership.
