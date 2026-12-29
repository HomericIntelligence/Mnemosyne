# Config Entry Removal — Notes

Supporting evidence for the main skill. Source details are generalized. No
internal identifiers, paths, or issue references are stored here.

## Source of the default-path loader lesson

- A shipped data file (a model recipe) was retired from the default resource
  directory. The recipe stayed in the repository only as a test fixture so tests
  that need that shape can continue.
- Tests that build call sites through a loader helper were updated in the first
  change. Two tests named only the logical entry and called the loader without an
  explicit fixture directory. The loader default still pointed to the retired
  path, so both failed with a missing-file error after merge. An explicit fixture
  directory in the test helper fixed both, and a related source-digest test
  passed in the same run.
- A test that builds a temporary configuration tree from the production seed
  needed the fixture published into that tree; the fixture in the test directory
  alone was not visible.
- A previous-release capture lists tracked paths for multiple tags. Old tags
  still carry the shipped file; post-retirement tags carry only the fixture. The
  capture path list accepts both and omits a path absent from a tag; the probe
  checks the shipped path first and falls back to the fixture.

## Verification

- Two failing tests reproduced the missing-file error on a local validation host
  and passed after the explicit fixture directory change (3 passed in the focused
  run, including the source-digest test).
- The follow-up change passed its required CI checks and merged.
- Other changed test modules were run locally in focused batches. Platform-only
  permission and process tests were inspected statically and left to CI.

## Limits

- The original local validation host could not execute platform-only permission,
  process, and descriptor tests.
- The retirement change was reviewed before merge. A post-merge review found the
  missed default-path call site; the pre-merge search did not find it.
