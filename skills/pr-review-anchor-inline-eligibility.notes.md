# PR Review Anchor Inline Eligibility — Notes

## Session evidence (2026-10-08)

One live terminal GO delivery in a fresh round-1 review of a product repository under the
two-sided review exchange.

- The review head was one commit behind the base branch, so the review record's bound base
  commit differed from the git merge base. The anchor-proof helper ran against the local
  immutable checkout with the record base OID and the exact head OID.
- The round raised two new nonblocking findings on one changed file: one on an added line
  and one on an unchanged line.
- For the unchanged-line finding, the zero-context diff (`git diff -U0`) listed the first
  head-side hunk three lines below the finding. Working from those zero-context ranges led
  to a summary-only classification in the working notes.
- The default-context unified diff showed one hunk whose head-side range started at the
  finding's line. The finding was the first leading context line of that hunk.
- `anchor_proofs.py` emitted `publication: "inline"` with side `RIGHT` for both findings,
  plus the two hunk digests and the merge base. The canonical manifest JSON was pasted into
  the review carrier's anchor annex.
- The terminal closure manifest listed both findings in `comments` and an empty
  `summary_finding_ids` list. The delivery helper regenerated the manifest from immutable
  source, passed the equality and partition checks, published the terminal carrier,
  generated the closure responses, and resolved both inline threads.

## Invariant and limit

The invariant follows from the helper's documented classification: a summary-only source
location is `outside_bound_hunks` when the line exists and lies outside both original hunk
sets, so a line inside a default-context hunk is inline-eligible. The evidence is one live
delivery; the helper's regenerated-manifest check is deterministic and fail-closed, so a
wrong split fails before any forge write.
