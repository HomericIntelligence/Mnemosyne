# Notes: multi-artifact-checkpoint-failure-safety

Privacy-safe supporting evidence. Repository names, issue numbers, comment
identifiers, commit identifiers, and local paths are withheld.

## Case: manifest and patch sidecars across periodic and timeout snapshots

- Context: an automation checkpoint writes an owner-only JSON manifest and a
  bounded tracked-diff sidecar in a lane metadata directory. Periodic, dispatch,
  and timeout snapshots can replace the previous generation. On repair, the
  public read returned "no record" for every `OSError`, and cleanup removed
  sidecars after a logged unlink error.
- Defects found by independent review:
  1. The bounded capture argument tuple started with the diff subcommand and
     omitted the executable. The operating system started another utility, and
     patch capture produced no diff while mocked tests still passed.
  2. A transient manifest read error was collapsed to absent. A subsequent
     failed capture then replaced the valid manifest with patch-free JSON and
     removed its referenced sidecar.
  3. Captured bytes decoded with `surrogateescape` were passed as text to a
     strict UTF-8 secure writer. Encoding raised `UnicodeEncodeError`, so the
     checkpoint degraded to patch-free JSON.
  4. A failed manifest unlink logged a warning and continued. Referenced
     sidecars and generated orphan patches were removed while the manifest
     remained.
- Repair:
  - Added the executable to the capture tuple and added a temporary real
    repository regression for tracked text changes.
  - Kept the absent and malformed cases distinct from uncertain read failures.
    A read `OSError` now stops the write before replacement or cleanup, while
    the discard path logs and returns before sidecar cleanup.
  - Recovered exact capture bytes with `surrogateescape` encoding and extended
    the canonical atomic secure writer to accept binary content without text
    encoding. A real process test used a changed tracked file containing an
    invalid UTF-8 byte and checked exact bytes, byte count, SHA-256, and mode
    `0600`.
  - Returned immediately when JSON unlink failed. A test asserted that the
    manifest, referenced sidecar, and orphan all remained.
  - Left bounded sidecar verification and timeout behavior unchanged.

## Verification evidence

- Focused failure-path and real-process tests passed for all four defects. The
  test sequence first produced five expected failures, then passed after the
  repair.
- Applicable checkpoint, stage, and secure-I/O suites passed: 114 tests.
- Explicit bounded-capture tests, including limit, exact output, timeout, and
  inherited-pipe behavior, passed: 5 tests.
- Static lint, format, and type checks for the changed files passed.
- A signed commit with a matching sign-off trailer was pushed to the repair
  branch. Independent re-review was requested and was pending at capture.
