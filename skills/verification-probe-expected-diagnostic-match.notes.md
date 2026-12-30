# Verification Probe Expected Diagnostic Match — Notes

Supporting evidence for `verification-probe-expected-diagnostic-match`.
All identifiers are generalized. Repository names, request numbers, commit
identifiers, hostnames, and local paths are withheld.

## Source session evidence

A read-only closeout ran a plan's verification command. The plan expected a
missing-path usage error from the test runner:

- Expected: `ERROR: file or directory not found: <path>`, exit code 4, zero
  tests collected.
- First run: the runner started, synchronized default dependencies, then failed
  while loading the test `conftest` with `ModuleNotFoundError` for the project
  package.
- Cause: the project declared the test runner in an optional dependency group
  that the first synchronization did not install. The launcher resolved a runner
  from the host environment, whose interpreter did not include the project
  checkout.
- Repair: synchronize the dependency group (`uv sync --extra dev`), then call
  the project interpreter directly (`<venv>/bin/python -m pytest <target>
  --collect-only -q`).
- Re-run result: `ERROR: file or directory not found: <path>`, exit code 4,
  zero tests collected. The probe then proved the target path was absent.

## Limit

The recorded evidence shows one environment class: a launcher fallback to a host
runner because the project environment lacked an extra. The decision rule does
not depend on that tool. Any failure that occurs before the probe reads its
subject is not evidence for the subject's state.

## Related failure classes

A timeout, an interrupted run, a permission denial on the harness, or a missing
configuration file can also stop a probe before it reaches the subject. Use the
same comparison rule: require the diagnostic that names the subject.
