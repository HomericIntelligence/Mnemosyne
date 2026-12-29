---
name: config-entry-removal-repo-wide-identifier-sweep
description: "Remove an entry (a model, a tenant, a feature flag, a pool, an environment) or a file (test, script, fixture) from the repository without leaving tests, docs, or tooling that still name it. Use when a change deletes a configuration entry, a test or script whose entries live in path-keyed contract surfaces (tier lists, duration maps, surface allowlists, pre-commit configuration, workflow job lists), when you must choose which test suites to run before the first push, or when CI fails after a removal in suites that were not in a hand-made list. Also covers reading the CI result: environmental failures versus flakes versus real breaks."
category: testing
date: 2026-12-19
version: "1.1.0"
user-invocable: false
verification: verified-ci
tags:
  - config-removal
  - reference-sweep
  - grep-before-push
  - test-selection
  - generated-docs
  - ci-triage
  - flaky-test
  - second-review-cost
---

# Config Entry Removal: Search the Whole Repository Before the First Push

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-19 |
| **Objective** | Remove one entry from shared configuration and push once, with no later fix commit. |
| **Outcome** | A repository-wide identifier search selects the files to fix and the tests to run. A hand-made list of "related" suites missed three tests. |
| **Verification** | verified-ci. The failure and the fix were seen in one CI cycle. The rule is a process rule. |

A fix commit after the first push is expensive. It needs a second independent review and a
second CI cycle. With a slow runner queue this can take more than an hour. A search before
the first push costs seconds.

## When to Use

- A change deletes an entry from shared configuration: a model, a tenant, a feature flag,
  a pool, or an environment.
- You are about to choose test suites from memory ("the ones that look related").
- CI fails after a removal in files that you did not run. Some tests still load or assert
  the removed entry by name.
- A broad local run shows failures in files that name no removed identifier.
- One timing-sensitive test fails while every other job is green.

## Verified Workflow

### Quick Reference

```bash
# 1. Before the first push: every identifier of the removed entry, whole repository.
git grep -n -I -e '<id>' -e '<alias>' -e '<file-stem>'      # or: grep -rnI ...
# 2. Fix or re-point every hit. Then run exactly the files the search returned.
python -m pytest $(git grep -l -I -e '<id>' -- 'tests/**' | sort -u)
# 3. Regenerate derived documents with the repository exporter, then check them.
<exporter> ; <exporter> --check
# 4. Read CI: strip color codes, read FAILED lines first.
gh run view <run> --log-failed --job <job-id> | sed 's/\x1b\[[0-9;]*m//g' | grep -E 'FAILED|Error'
```

### Suggested Approach

1. Collect every spelling of the entry: its key, its file name or stem, its display name,
   short aliases, and the text inside parametrized test ids. Search all of these.
2. Search the whole repository with a plain recursive grep. Include tests, scripts, docs,
   source, generated docs, and fixtures. Do not exclude a directory because it looks unrelated.
3. Handle each hit by kind:
   - **Reference that is now wrong**: delete it, or fix it.
   - **Test that needs "some valid entry"**: re-point it to an entry that stays in the
     configuration. Say in the commit message why you chose that entry.
   - **Set or list comparison that contained the entry**: update the expected value from
     the new configuration, not by copying the observed output.
   - **Generated document derived from the configuration**: regenerate it with the
     repository exporter. Verify with its `--check` mode. Never edit it by hand.
4. Run exactly the test files that the search returned, plus the generated-docs check.
   Do not replace this set with a list chosen from memory.
5. Push once. Put the search command and its result in the pull request.

### Contract-surface sweep

A removal that deletes a file also removes the entries that name the file in stateful
contract surfaces. The plain recursive grep finds those entries, but they live in
path-keyed maps, not in prose: a tier list, a duration map, an allowlist, pre-commit
configuration, a workflow job list. They fail later validation, a review, or CI rather
than the first push.

| Surface kind | Example entry |
| ------- | ------- |
| Test-tier list | file → tier |
| Per-file duration or timing map | file → measured duration |
| Surface allowlist | path pattern → allow |
| Pre-commit configuration | file → hook |
| Workflow job or step list | file → job |
| Documentation references | file → command or path |

Remove the stale entry in the same commit as the removal. A stale entry passes the search
and the first push; it fails a later validation, a reviewer, or CI — the exact fix-up
cost this lesson exists to avoid.

### Reading the CI result

1. A failed job log is available through the API when that job completes, even while the
   run is in progress. Fetch it early.
2. Strip terminal color codes before you grep. The CLI refuses output that holds escape
   sequences unless you allow it.
3. Read the `FAILED` lines first. Then decide between "my change" and "flake".
4. **Many failures in one file that names no removed identifier**: do not chase them.
   Compare with CI on the same head. If CI ran that file green, the cause is the local
   environment (for example process-group or launcher tests on a shared compute node).
   Write one pull-request note. Do not change code.
5. **One failure in a timing-sensitive test** (for example "socket did not appear within N
   seconds") while all other jobs are green is a flake. Wait until the whole run finishes,
   because a run in progress cannot be re-run. Re-run only the failed job once. Write one
   pull-request comment. Do not change code.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | --------------- |
| Hand-made suite list | Ran the suites that looked related, all green, then pushed | Three tests in other suites still loaded or asserted the removed entry. One rendered it and raised "has no registered artifact". One compared a set that still held it. | Select tests from the search result, not from memory. |
| Chase local failures | Tried to fix many failures in one file after a broad local run | That file named no removed identifier. CI ran it green on the same head. | Compare with CI first. Environmental failures need a note, not a fix. |
| Hand-made prose triage | Triaged the removal on prose hits, tests, and imports, and pushed. The path-keyed entries in the tier list, duration map, allowlist, and pre-commit config survived the push. | Review caught stale entries, and the fix commit followed the review instead of the search. | Search the whole repository for the file's spellings; sweep the stateful contract surfaces in the same commit, not as a follow-up to review feedback. |
| Re-run a live run | Tried to re-run a failed job while the run was in progress | The service refuses a re-run until the run finishes. | Wait for the whole run, then re-run the failed job once. |

## Results & Parameters

- Search scope: whole repository, plain recursive grep, all spellings of the identifier.
- Test scope: the files returned by the search, plus the generated-docs `--check`.
- Flake action: one job re-run, one comment, no code change.
- Contract surfaces: sweep the path-keyed tier lists, duration maps, allowlists, pre-commit configuration, and workflow job lists in the same commit as the removal.

## Verified On

One removal of a configuration entry. The first push used a hand-made suite list. CI then
failed three tests in other suites, which needed a fix commit, a second review, and a second
CI cycle. One later timing-sensitive failure was a flake that passed on one re-run. One removal of test and script files where the first push missed the path-keyed contract surfaces left stale entries in the tier list, duration map, allowlist, and pre-commit configuration; review caught the stale entries and the fix commit followed the review.

## References

- [planning-removal-scope-all-expressers](planning-removal-scope-all-expressers.md): scope a
  removal of a refusal or guard by every gate that expresses it.
- [testing-stale-assertions-after-config-channel-migration](testing-stale-assertions-after-config-channel-migration.md):
  update, re-point, or delete a stale test.
- [generated-artifacts-stale-after-input-change-pinned-regeneration](generated-artifacts-stale-after-input-change-pinned-regeneration.md):
  regenerate derived artifacts with pinned tools.
- [ci-transient-flake-and-environment-failures](ci-transient-flake-and-environment-failures.md):
  more transient CI failure classes.
