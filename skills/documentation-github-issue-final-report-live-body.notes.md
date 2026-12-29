# Notes: GitHub Issue Final Report Live Body

Supporting evidence for
[`documentation-github-issue-final-report-live-body`](./documentation-github-issue-final-report-live-body.md).

## Case: reviewed-plan finalization after post-review closure and a contract change

Private issue-plan exchange, privacy-generalized.

### Observed sequence

1. An author published one canonical plan comment for an already-satisfied issue. The plan mapped
   every issue acceptance criterion to evidence and named one remaining non-code step: an
   authoritative person closes the issue.
2. An independent review of that exact plan returned terminal GO with complete coverage and zero
   required findings. A planning label was applied to the issue.
3. The finalization step did not run at that time. Later, an unrelated merged change closed the
   issue. The installed skill corpus was also upgraded and no longer included the review-exchange
   helper or the finalization marker that the earlier steps used; the old helper path from the
   earlier turn was absent.
4. Finalization resumed from the live issue record. The live issue body bytes and both comment
   digests were unchanged since the review. The issue was closed with its label and assignment
   unchanged.

### Finalization actions

- Built the handoff from the original issue body requirements, the reviewed plan, and the terminal
  review. Kept all four acceptance bullets from the body even though the snapshot extraction
  returned an empty acceptance list because the body heading was not in the helper's preferred set.
- Recorded the observed closure as status in the handoff, with the closing change identity and date.
  The closing change was then referenced as status only, not as a new requirement.
- Followed the installed finalization contract: no finalization marker, one issue-body replacement
  through the forge issue edit mechanism, then a live body fetch. The live body matched the
  candidate bytes and its SHA-256 digest exactly.
- Kept the actor-owned plan and review comments because the request was a continuation and did not
  authorize cleanup. Reported their identities and the exact deletion commands.
- Left pre-existing unrelated untracked files in the repository checkout unchanged.

### Limits

- One live finalization case. The comment-deletion path was not exercised because cleanup was not
  authorized.
- The installed corpus had no carrier helper. An older local source checkout still held the retired
  helper, and it was not used; the installed contract governed.
- The snapshot extraction helper returned an empty acceptance-criteria list for the nonstandard
  heading. Requirement mapping came from the live body bytes, not from the extractor output.
