---
name: verify-release-candidate-ref-freshness
description: "Verify that a version-labeled release-candidate branch or ref contains the previous release before you test it or report results for that version. Use when: (1) a task names a release version or candidate branch but the version has no tag, (2) the candidate branch head may be an ancestor of, or diverged from, the previous release tag, (3) a failing test at the candidate ref could already be fixed in the previous release, or (4) you must bind every result to the exact tested commit."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [release-candidate, branch-freshness, git-ancestry, merge-base, release-tag, stale-branch, test-target, version-label, evidence-binding]
---

# Verify Release Candidate Ref Freshness Before Testing

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Establish whether a version-labeled release-candidate branch or ref is the artifact that the requested version claims, before test work starts or results are reported for that version. |
| **Outcome** | Operational. A candidate branch head was 27 commits behind the previous release tag. The ancestry check changed the report from claimed release failures to a stale-branch finding and bound every result to the tested commit. |

## When to Use

- A task asks to test, review, or report on a version-labeled release branch, and no tag exists for that version.
- The branch name contains a new version, but its head may not contain the previous release.
- A test fails at the candidate ref, and the same test or code path may have changed in the previous release tag.
- You are about to run a long test suite, publish a validation report, or file defects attributed to a version label.
- You must tell whether the candidate is stale (an ancestor of the previous release) or diverged from it.

## Verified Workflow

### Quick Reference

```bash
# Resolve the version label. A tag is a release point; a branch name is not.
git rev-parse --verify "refs/tags/<version>^{commit}"          # fails -> the version has no tag
CANDIDATE=$(git rev-parse --verify "<candidate-ref>^{commit}") # exact commit to bind all results to
PREV=$(git rev-parse --verify "refs/tags/<prev-release-tag>^{commit}")

# Does the candidate contain the previous release?
git merge-base --is-ancestor "$PREV" "$CANDIDATE"             # rc 0 = contains it; rc 1 = does not

# Classify a candidate that does not contain the previous release.
git merge-base --is-ancestor "$CANDIDATE" "$PREV"             # rc 0 = candidate is an ancestor (stale)
git rev-list --count "$CANDIDATE..$PREV"                      # commits of the previous release missing here

# Check whether a failing test or code path already changed after the candidate.
git diff --stat "$CANDIDATE" "$PREV" -- <test-or-source-paths>
```

### Suggested Approach

1. Bind the subject to a commit SHA. When the requested version has no tag, record that the candidate is untagged and use the branch tip SHA as the tested subject. Do not use the version label as the subject identity.
2. Compare the candidate against the previous release tag before you start a long test run. Decide from the ancestry result:

| Ancestry result | Meaning | Action |
| --- | --- | --- |
| Equal SHAs | the candidate has no new content after the previous release | Report that the candidate is not a newer version. |
| `$PREV` is an ancestor of `$CANDIDATE` (rc 0) | the candidate contains the previous release | Continue testing. Bind every result to the candidate SHA. |
| `$CANDIDATE` is an ancestor of `$PREV` (rc 0, reverse check) | the candidate is a stale branch behind the previous release | Stop before the test run. Report the candidate SHA, the previous release tag, and the commit distance. Ask for a branch refreshed from the default branch, or qualify every result to the stale SHA. |
| Neither contains the other | the candidate diverged and omits the previous release | Report the omission. Get an owner decision before you treat it as the release candidate. |

3. When you test a stale branch because the requester wants that snapshot, put the candidate SHA, the untagged state, and the stale relationship in the report header. Do not call the results "<version> results".
4. Check each failure against the previous release before you call it a defect: `git log --oneline "$CANDIDATE..$PREV" -- <test-path> <source-path>` and `git diff "$CANDIDATE" "$PREV" -- <paths>`. A failing test that the previous release already rewrote or fixed is a stale-branch artifact.
5. When the candidate is stale, recommend refreshing or re-cutting the branch from the default branch and then repeating the ancestry check. Do not repair the old snapshot to make release claims.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Trust the version label in the branch name | Started a full interface test suite on the release-candidate branch without checking its ancestry | The branch head was 27 commits behind the previous release tag. The results described an old snapshot, not the claimed version | Resolve the candidate SHA and check ancestry against the previous release tag before a long test run |
| Call failures at the candidate head release blockers | Reported two failing tests at the candidate SHA as defects in the new version | The previous release tag had already rewritten those tests and the related service code | Compare failing tests and their code paths against the previous release tag before you call a defect |
| Treat an absent version tag as evidence that the branch is new | Inferred from the missing tag that the branch held unreleased new work | Tag publication is a separate step. An untagged branch can still be older than the previous tagged release | Check the previous release tag ancestry instead of inferring from tag absence |

## Results & Parameters

### Configuration

```bash
CANDIDATE=$(git rev-parse --verify "<candidate-ref>^{commit}")
PREV=$(git rev-parse --verify "refs/tags/<prev-release-tag>^{commit}")
git rev-parse --verify "refs/tags/<version>^{commit}" || echo "untagged candidate"
git merge-base --is-ancestor "$PREV" "$CANDIDATE" && echo "contains previous release"
git merge-base --is-ancestor "$CANDIDATE" "$PREV" && echo "stale ancestor of previous release"
git rev-list --count "$CANDIDATE..$PREV"
```

### Expected Output

- One exact candidate SHA and whether the requested version has a tag.
- One ancestry verdict: contains the previous release, is a stale ancestor (N commits behind), equals it, or diverged.
- Test evidence bound to the candidate SHA, with no version-label-only claim.
- Failures re-checked against the previous release tag before defect filing.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A repository with version-labeled release branches | Offline CLI interface test of an untagged release-candidate branch, 2026-10-27 | The requested version had no tag, and the candidate branch head was an ancestor of the previous release tag, 27 commits behind. The previous release already held rewritten tests that failed on the candidate head. All evidence was bound to the candidate SHA, and the report recommended refreshing the branch. See [notes](verify-release-candidate-ref-freshness.notes.md). |

## References

- [Verify the worktree base before building](verify-worktree-base-before-building.md) — verify the base when you create a worktree.
- [Release validation describes its own subject](release-validation-running-source-mismatch.md) — compare tag and release labels with the source that a lane runs.
- [Shared-host test environment pinning and failure baseline](testing-shared-host-env-pinning-and-baseline.md) — attribute failures after the tested subject is established.
