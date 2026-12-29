# Notes: Verify Release Candidate Ref Freshness Before Testing

Supporting evidence for `verify-release-candidate-ref-freshness.md`. Repository names,
paths, and commit identifiers are omitted; substitute site values.

## Case: untagged release candidate behind the previous release (2026-10-27)

A task asked for an interface test of a new version. The version had no tag or release.
A branch carried the version label in its name. The live deployment ran the previous
version, so the candidate test was offline only.

| Probe | Result |
| ----- | ------ |
| `git rev-parse --verify "refs/tags/<version>^{commit}"` | failure: no tag for the requested version |
| Candidate branch head | commit A (the tested subject) |
| Previous release tag | commit B |
| `git merge-base --is-ancestor <prev-tag> <candidate>` | rc 1: the candidate does not contain the previous release |
| `git merge-base --is-ancestor <candidate> <prev-tag>` | rc 0: the candidate is an ancestor of the previous release |
| `git rev-list --count <candidate>..<prev-tag>` | 27 commits behind |
| `git diff <candidate> <prev-tag> -- <test path> <service path>` | the previous release had changed both the test expectations and the related code |

Effect on the report:

| Without the ancestry check | With the ancestry check |
| -------------------------- | ----------------------- |
| The full suite ran against the candidate head. Two failures were listed as candidate defects | Both failures traced to behavior and tests rewritten in the previous release tag. The report marked them as likely superseded and recommended refreshing the branch |
| Results carried the version label | Results bound to the candidate SHA, with the untagged state and the stale-ancestor relationship at the top of the report |

Recovery: refresh the candidate branch from the current default branch, repeat the
ancestry check, and run the tests again. The stale branch remains useful as a baseline
if the report names the SHA and the stale relationship.

## Command details

`git merge-base --is-ancestor A B` returns rc 0 when A is an ancestor of B, and also
when A and B are the same commit. Check equality first if that distinction matters.

`git rev-parse <tag>` on an annotated tag returns the tag object identifier. Use
`<tag>^{commit}` to resolve the commit identifier that `merge-base --is-ancestor`
compares.
