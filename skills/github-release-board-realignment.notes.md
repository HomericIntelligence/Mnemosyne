# Notes — github-release-board-realignment

Evidence for `github-release-board-realignment.md`. Generalized per the
privacy rules; repository identity, issue numbers, and internal identifiers
are withheld.

## Measured pass (2026-10-23/24)

Environment: GitHub repository with ~700 open issues and ~21–30 open PRs;
pre-existing release-automation wave machinery; `gh` CLI without a
`milestone` subcommand (REST fallback required).

Starting state: 5 milestones partially populated from a first-pass plan;
~430 issues unmilestoned; every open PR unmilestoned; a restated calendar
arriving in two amendments (a typoed date, then a three-way split of the
nearest cut).

### Pass results

1. Retitled and re-dated the 5 existing milestones by `PATCH` on their
   numeric IDs. Zero membership loss; the renamed milestones kept all
   assignments through the retitle.
2. Created 8 additional milestones through the REST API fallback.
3. Swept ~430 unmilestoned issues with the ordered bucket rules
   (pins > labels > title prefixes > keyword families > catch-all).
   Per-item failure capture: zero failures across ~600 `gh issue edit`
   calls when run with a tolerant loop; missing or closed numbers land in
   the failure log instead of aborting the batch.
4. Title-prefix missort found on review: one `[bug]:`-titled issue with no
   label had fallen into a keyword bucket; moved to the bug milestone
   before applying. Lesson preserved in the main skill's rule order.
5. Midnight-UTC due dates rendered one day early in the milestone list;
   corrected by re-setting `due_on` with `T12:00:00Z` and reading back.
6. Three-way split of one cut (~150 issues) applied by explicit ID-pin
   lists; 5 items missed by the lists defaulted into the nearest cut and
   were reviewed before final assignment.
7. Overnight arrivals (~7 issues, ~11 PRs, created by wave automation) were
   re-swept by linked-issue classification; one review mistake (a docs PR
   assigned to the CI milestone instead of the docs milestone) was caught
   on read-back and corrected.
8. Two self-declaring arrivals (an issue naming a target engine version in
   its title that overlapped an existing planning issue) were kept and
   cross-linked rather than closed; the linkage comment is the conflict
   record.

### Board after the realignment

- Zero unassigned issues, zero unassigned PRs (verified by both queries).
- 13 milestones, one tracker epic each, labels `epic` + `state:skip` so
  dispatch automation ignores them.
- Transfer and split records appended to the affected tracker bodies as
  history sections; no roster lines deleted.

## Provenance

- Delivery base: `8cdb8d577bc7e984bfcd295b855a91e77cc5a65d` (main, refresh
  verified at write time).
- Duplicates checked at write time: `audit-epic-sequencing-milestone-attachment`
  (different intent: one known child list, one new milestone, wave
  sequencing — no retitle, no board sweep, no PR sweep), plus non-matching
  hits for milestone, board, sweep, and due-date keywords
  (`github-issue-workflow-and-preflight-gates`,
  `github-issue-blockedby-bulk-linking`, `track-implementation-progress`,
  `atlas-go-dashboard-milestone-delivery`).
- Open PRs at write time: 3, none touching a milestone- or board-intent
  skill.

## Measured member reclassification pass (2026-11-16)

Environment: one release-cut milestone with 270 members (269 open, 1 closed)
in a large inference-platform repository. The owner restated cut scope rules:
work tied to one deferred cluster moves to a later maintenance cut, and work
tied to an engine feature and to non-core model families moves to a later
minor cut. Core-model and shared-infrastructure members stay.

### Pass results

1. Scan: title plus body token scan over length-capped body snippets found
   candidates per rule; the same scan with full untruncated bodies found six
   additional candidates that the capped scan missed. Both result sets were
   reconciled before classification.
2. Context review: every hit's surrounding text was read and classified.
   Ownership rules: titled model/feature/cluster work, family epics,
   family qualification and staging children, and pinned image/configuration
   members for the family. Verified incidental mentions that stayed:
   rollout-target lists, incident examples, revision-pin tables, cluster-id
   enumerations in configuration references, mechanism descriptions, and
   shared fair-share or capacity mechanics that name models as data.
3. Consumer-scoped markers: five shared-mechanism members whose bodies state
   that the source requirements apply to the named consumer only, with the
   shared mechanism keeping its existing general scope, stayed in the source
   cut when the consumer family moved. Only family-owned members transferred.
4. Mixed members: three borderline members (a general mechanism with deferred-
   cluster context, an image fix discovered by one family's campaign, and a
   multi-model maintenance step covering one core and one non-core model)
   were resolved by explicit operator direction to move.
5. Application: 32 moves (2 members to the deferred-cluster cut, 30 to the
   deferred-family cut) applied one item at a time with per-item failure
   capture. Zero failures.
6. Verification: per-milestone counts before and after (source lost exactly
   the moved count; each destination gained exactly its moved count), a
   residual-membership re-scan confirming none of the moved numbers remained,
   and a residual token scan whose remaining mentions were each verified as
   incidental.
7. Tracker-epic reconciliation: the release-plan epic recorded a dated
   operator direction that claimed the transferred family as cut scope. The
   epic was reconciled in the same pass: a supersession comment naming the
   new direction and the full move list, a body rewrite of the affected
   section that records which members moved and which stayed (naming the
   shared mechanisms that stay and their scope quote), a new out-transfer
   section, and an epic retitle that drops the superseded scope. The
   umbrella migration epic stayed in the source cut: it spans several
   targets and is not deferred-subject work.

### Provenance

- Delivery base: `bd14472022a82a747117830307e7703c14d7d220` (main, refresh
  verified at write time).
- Duplicates checked at write time: `github-milestone-gh-cli-release-sweep`
  (milestone creation and backlog assignment mechanics, not member
  reclassification), `github-accidental-bulk-milestone-undo` (timeline
  forensics for an accidental batch, different intent), plus non-matching
  hits for triage and issue-workflow keywords.
- Open PRs at write time: 3, none touching this artifact; one open PR is a
  corpus-wide privacy generalization pass that does not list this file.

## Live-release-campaign pass (2026-12-19 to 2026-12-21)

Environment: a single release campaign of a large inference-platform repository
(milestone with ~128 issues and ~45 PRs; multi-agent support lanes; owner-side
release promotion in flight). The support lane kept the board consistent
without release authority.

Measured outcome:

- Arrivals continued after every pass: newly created PRs that referenced
  milestone issues were assigned to the milestone (e.g. one PR opened mid-
  campaign with the milestone issue in its title and body). A PR whose body
  referenced a non-milestone issue was left unassigned.
- Verified zero-unassigned queries before and after each pass; the board
  went from 50 open / 66 closed to 34 open / 84 closed and then to
  **0 open / 126 closed** with a live release going through promotion,
  profile fixes, and promotion-profile repair.
- The release-vehicle PR ("Promote main into the cut") named milestone issues
  in its body but was deliberately left unassigned; the milestone is the
  backlog the release closes, and the vehicle is the release lane's artifact.
- GO verdicts and the docs-gap owner ruling flipped labels in bulk; each
  boundary (labels flipping, merges landing, the promotion vehicle opening)
  was followed by a board read-back. The read-only support lane never
  reviewed, labeled, merged, tagged, or published.

### Provenance

- Delivery base: `098cd64acff5b408a2157d57d099731725c6b639` (main).
- No new duplicates discovered at write time: `github-release-board-
  realignment` is the sole entry covering the PR-to-milestone assignment
  intent; `release-outcome-verified-before-lane-close` covers lane closure
  and release verification, a different intent.

## Milestone-bounded epic roster pass (2026-12-27)

Environment: one release-tracker epic with 74 checklist roster entries in a
large inference-platform repository. The epic was assigned to a follow-up
milestone after the prior release cut. Owner direction: move every issue that
is not part of the target milestone off the epic.

Measured outcome:

- The sub-issues API returned zero nodes; the body markdown checklist was the
  only membership record.
- Milestone assignment was the inclusion rule: 13 checklist entries matched
  the target milestone and stayed; 61 entries in earlier and later milestones
  were removed. One additional target-milestone issue remained in the deferral
  section, for 14 issue references total.
- The body also held non-roster `#N` references in a release-train header, a
  completed-work status paragraph, and a deferral note. Those references were
  removed from the body to satisfy the "off the epic" direction; the complete
  removed set, grouped by destination milestone, was posted as a comment.
- Two issues changed state during the operation. A second live-state read
  after the body write found one stale checkbox and corrected it. Final
  verification: all 14 body references resolved to the target milestone and
  all 13 checkboxes matched live state.

### Provenance

- Delivery base: `ccb2bfc6ded893eff19775e4ff24952bdac9cded` (main, refresh
  verified at write time).
- Duplicate and open-PR checks at write time: `github-release-board-realignment`
  remained the sole entry for milestone/PR board alignment and tracker-epic
  records; `planning-epic-verify-live-child-state` covers live child-state
  verification during planning but not epic-roster pruning; no open pull
  request touched the selected artifact.

## Multi-release campaign tracker closure pass (2026-12-28)

Environment: one multi-release campaign tracker with an epic label and a
dispatch-skip label in a large inference-platform repository. Owner direction:
move every unfinished item into the per-release epics, then close the tracker.

Measured outcome:

- The tracker had two open formal sub-issues and five closed formal sub-issues.
  Its body and related epics named 34 open items across six live release
  milestones. Inventory used every body reference and linked epic, not only
  formal sub-issues.
- Two open items were attached to a closed patch milestone. Both moved to the
  matching live release milestone before transfer.
- One live destination milestone had 18 open items and no tracker epic. A new
  tracker epic was created with the full open roster, including six variant
  rows.
- Five existing release epics received roster entries and dated in-transfer
  sections that named the source tracker; checklist states were synced to live
  issue state. The tracker body gained a closure note, and the closure comment
  grouped the 34 transferred references by destination epic and recorded the
  two milestone corrections.
- One open promotion epic named the campaign tracker as delivery owner. Section
  B was updated to link the live per-release epics, the closed tracker line was
  checked, and a cross-reference comment was posted.
- Final readback: the campaign tracker was closed as completed, both corrected
  items showed the live milestone, all six release epics carried the transfer
  record, and the promotion epic pointed to live epics. No repository file,
  routing state, release, or live-cluster state changed.

### Provenance

- Existing-PR amendment of the open `github-release-board-realignment` pull
  request. The amendment base is the bound PR head
  `cab462bc42519f97c949e39ac74a76106bb9eebb`; the PR base remains
  `ccb2bfc6ded893eff19775e4ff24952bdac9cded` (main).
- Local knowledge refresh reported unavailable because local `main` was not an
  ancestor of the upstream revision. The worktree was bound directly to the PR
  head OID fetched from the origin repository.
- Duplicate and open-PR checks at write time: `github-release-board-realignment`
  remained the sole entry for milestone/PR board alignment and tracker-epic
  records. The only open pull request that modified this artifact was amended
  in place instead of opening another pull request.

## Frozen keep set during an unassigned sweep (2026-11-30)

A release train had one cut reduced by an earlier triage from 210 open members
to a 71-item keep set: the tracker, 35 plan-listed items, and 35 same-theme
hygiene items. 139 members moved to eight later milestones.

The later sweep found 153 open issues with no milestone:

- 90 were children of 16 epics. They inherited the parent epic milestone.
- 62 were standalone and took the milestone that matched their theme.
- One issue arrived between the plan and the write loop and joined the same
  pass under the same rules.

Of the 153, 24 matched the frozen cut's CI/test/qualification theme. The
theme-only assignment would have raised the cut from 71 to 95 on its due date.
The owner chose to keep the 71-item set and send the 24 to the pre-GA
catch-all milestone. The decision used the current count and the count after
the addition as the evidence.

After the sweep, the frozen cut read 72, not 71. A set difference against the
recorded keep set found one new issue created after the pass that already
carried the cut. The pass did not assign it. Verification compared the
milestone of every open issue with the recorded plan: zero wrong or missing
assignments, and zero unassigned issues.

The triage record was appended as a new dated section on the release tracker
epic body. Earlier plan sections stayed unchanged. A single comment summarized
the result by destination milestone.
