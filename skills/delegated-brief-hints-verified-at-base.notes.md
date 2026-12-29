# Supporting evidence: delegated-brief-hints-verified-at-base

Privacy-safe session details for [delegated-brief-hints-verified-at-base.md](delegated-brief-hints-verified-at-base.md). Project, repository, path, and issue identifiers are withheld.

## Source context

- One resumed issue-plan authoring session in a multi-session documentation planning wave. Two earlier sessions stopped before any forge write; their staging directory held a pre-fetched snapshot, a baseline build log, and pre-fetched sibling plan copies.
- The delegating brief named the base commit, required an ownership check before work, permitted reuse of the prior staging as hints but required a fresh verification of every item, and listed several hint groups: expected code anchors, semantic concepts for the page, a dependency label, a failure-count summary, sibling lesson versions, and a named absorbed-source path.
- One independent issue-plan review session in a documentation review exchange. Its coordinator brief cited a specific forge comment identifier for an approved sibling plan.

## Observed divergences (generalized)

| Hint group | Supplied hint | Verified at base or live | Action |
| --- | --- | --- | --- |
| Code anchors | A module path and a verification symbol as the authority layer | Both absent at the pinned base commit; the real lifecycle surfaces were different files and symbols | Substituted the verified anchors; recorded the absence as an anomaly |
| Semantic hints | Two status and absence terms plus one narrative example | Absent from the issue body, the approved sibling plans, and the base code | Not used; recorded as unverifiable hints |
| Dependency state | A specific plan-review rejection label on a skeleton tracker | Live label differed; the tracker had been decomposed into leaf issues, one leaf planned and two unlabeled | Recorded the live dependency chain and the stop rule |
| Failure count | A count of failing shard jobs quoted by an approved sibling plan | Live payload recount differed (shard failures, an integration job, and the main job failed) | Recounted from the live payload; recorded verified numbers |
| Lesson versions | Higher lesson versions quoted in sibling plans | The inspected checkout held lower versions | Recorded the checkout revision and cited the versions read from the inspected frontmatter |
| Prior staging | Stored snapshot and baseline build log from an earlier attempt | Fresh snapshot byte-identical; baseline strict build reproduced (exit 0, one pre-existing info line) in a detached worktree pinned at the base | Confirmed no drift; cited the fresh run |
| Absorbed source | An absorbed-source path named by the issue | Path absent at base; an earlier rewrite split the file and the section lived in a new interfaces page | Found the live section, confirmed no competing absorber across wave and closeout issue bodies, planned complete transcription from the live location |
| Cited comment identifier | A specific comment identifier for a sibling plan named in the delegating brief | The comment endpoint returned not found; the sibling issue's fresh snapshot held one comment carrying the plan marker, at a different identifier | Selected the live marker-qualified comment, bound the boundary check to it, and recorded the supplied-to-live replacement |

## Notes on the checks

- Base ancestry was confirmed after a fresh fetch; citations were read from the base commit with `git show`, `git grep`, and `git ls-tree`, not from the working tree.
- The fresh snapshot matched the stored snapshot on title, body, state, acceptance criteria, and comments; the stored copy was not cited as evidence.
- Sibling plans and counts were re-fetched live; each sibling plan carried exactly one current plan marker and its issue carried the approval label.
- The failure count was derived from the live job list for the run at the base commit, separating failed shard jobs, the integration job, the main job, and the passed jobs.
- The cited comment identifier was checked against the live comment endpoint and returned not found. The fresh issue snapshot selected the single marker-bearing plan comment; no sibling plan was read from the dead identifier.

## Verification limits

- Two sessions: one resumed authoring session and one review-exchange session. The checks were read-only Git, forge API, and local build commands; the published artifacts verified through the issue-exchange helper on fresh readback snapshots.
- No CI run for this lesson at capture time; corpus validation ran in the delivery worktree.
