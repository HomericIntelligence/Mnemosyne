---
name: path-independent-published-tree
description: "Keep a published source tree free of private paths and user-specific literals so a repository's path-independence check passes on the first CI run of a new branch. Use when a publication or privacy scan fails on private fragments in a published tree, especially in files that predate the branch and surface only on a fresh per-head run."
category: ci-cd
date: 2026-12-08
version: "1.0.0"
user-invocable: false
tags: [publication, privacy, path-independence, ci, archive]
---

# Path-Independent Published Tree

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-08 |
| **Objective** | Keep a publicly published source tree path-independent so a repository's publication check passes instead of failing on the first CI run of a branch that merely touches the tree. |
| **Outcome** | Operational. The violating files predate the branch; the first per-head run still surfaces them, and the fix lands in the same PR so the branch can merge. |

## When to Use

- A repository publishes a source tree (an archive, a release tree, an
  internal-to-public mirror) and runs a publication check over that tree
  (for example an automated scan for private storage paths, usernames, host
  names, or home directories).
- A pull request touches the published tree and its first per-head CI run
  fails on a publication scan — even when the violating files were committed
  before the branch existed.
- The tree contains tests that need optional local evidence (a mounted
  snapshot, a local corpus, a downloaded model) and those tests must stay
  runnable when the evidence is absent.
- You want to fix the tree without weakening the check, dropping tests, or
  pushing private literals into the public tree.

## Verified Workflow

### Quick Reference

```bash
# Run the publication check before touching code; record the failing fragment and files.
# Replace private literals with a placeholder, then re-run the check and the tree's tests.
grep -rn -i -e '<private-fragment>' <published-tree>
```

### Suggested Approach

1. **Run the publication check before you touch code.** The failing step log
   (or a local run of the check) gives the exact fragment and file list. Do
   not hypothesize the fix from a stale narrative.
2. **Classify the failure as pre-existing.** If the failing file predates
   the branch and the check is a repo-wide guard, fix the tree — not the
   check, and not by deleting the failing tests.
3. **Replace private literals with a placeholder.** A private storage root,
   a username, a host path, or a home directory must not appear in the
   published tree. Use a published-placeholder value such as
   `/path/to/<component>`. The placeholder must be the same kind of value a
   consumer would substitute at install time, so the path remains
   meaningful without exposing a site secret.
4. **Guard optional-evidence tests; keep the tests.** Tests that need a
   mounted snapshot or local corpus must:
   - skip cleanly when the placeholder target does not exist, using a
     `skipif` guard keyed on the placeholder's existence
     (for example `pytest.mark.skipif(not Path.is_dir(), reason="...")`);
   - keep their non-evidence assertions reachable so the non-evidence paths
     still test.
5. **Do not weaken the check.** Do not widen the forbidden-fragment list,
   exclude files from the scan, or remove the failing test to get green.
   A check that passes because it no longer scans is a check that no longer
   guards.
6. **Re-run the check and the targeted tests.** Record the check result and
   the test counts. The fix is done only when the check passes at the pushed
   head, not at a local draft.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Delete the failing tests | Remove the optional-evidence tests because they cannot run in CI | The tests disappear entirely; the published tree loses the coverage they carried | Guard with skip-if-missing; keep the tests and let them run when the optional evidence is mounted. |
| Weaken the check | Exclude the violating files from the scan or narrow the forbidden-fragment list | The publication check becomes vacuous; private literals can return | Fix the tree, never loosen the check. |
| Carry the violation to merge | Let the first CI run fail on an old file and merge anyway | The PR can never close its required check; the branch cannot merge | Fix the violating files in the same PR before the first per-head run passes. |

## Results & Parameters

### Configuration

```yaml
# Published-tree placeholder convention
snapshot_path: /path/to/<evidence>      # substituted at install time
# Test guard
skip_when_missing: true
skip_reason: "the <evidence> is not mounted"
```

### Expected Output

- Publication check passes at the pushed head.
- The targeted tests pass locally and skip cleanly when the optional
  evidence is absent.
- The published tree contains no private literals.
- The publication check still scans the same files it scanned before the fix.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Internal published archive | First CI run on a branch touching the tree failed the publication check on two files that predated the branch. The private snapshot path was replaced with a placeholder and the two snapshot-dependent tests were guarded with skip guards. | Publication check passes at the pushed head; the targeted tests pass and skip cleanly without the evidence. |

## References

- [pr-ci-failure-triage-preexisting-vs-introduced](pr-ci-failure-triage-preexisting-vs-introduced.md)
- [code-quality-enforcement-gates](code-quality-enforcement-gates.md)
