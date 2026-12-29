# Notes: review-exchange-prepublication-withheld-stand-down

Privacy-safe supporting evidence. Repository names, issue numbers, comment identifiers, commit
identifiers, and local paths are withheld.

## Case: parallel plan and review publication during author preparation

- Context: an issue whose requirement was already merged through a previous change. An independent
  author role was assigned to publish the canonical issue plan as a verification-and-closeout
  disposition bound to an immutable base commit.
- Timeline in one preparation window:
  1. The first canonical snapshot reported zero issue comments. Inspection returned
     `next_action=prepare_plan`. The plan preparation returned a ready create operation with
     precondition P1 and operation O1.
  2. Before the write, the fresh canonical snapshot reported two new comments authored under the
     same shared forge identity: one canonical plan marker and one round-1 issue-review marker. The
     re-prepare returned `withheld` with diagnostic `state_not_awaiting_author` and precondition P2
     different from P1.
  3. The withheld result stopped the write. No comment was created or edited.
  4. Inspection of the fresh snapshot returned ready with `phase=complete`, `verdict=GO`, and
     `next_action=finalize`. The review carried two nonblocking findings only. The plan and review
     summaries carried the same actor id as the snapshot actor.
  5. The published plan used the same closeout disposition, the same evidence-base commit, and the
     same evidence anchors. Its validation section named repository-contained commands and local
     receipts.
- Held checks:
  - the fresh snapshot comment completeness flag was true, and a later snapshot was byte-identical
    to it;
  - the reduced state digest was unchanged across two later inspections;
  - the published plan's reviewed scope matched the single artifact path surface.

## Decision branches

- Same-actor artifacts: the author id on the new plan and review equaled the authenticated snapshot
  actor id. This was normal exchange progress, not an ownership conflict. A foreign author id on a
  canonical marker would require a withhold and a human direction request.
- Role handoff: `next_action=finalize` named another skill and authorized actor. The author role
  stopped with zero forge writes and did not start a review or a body replacement.
- Resume request: a later continuation request for the interrupted author flow was answered by
  re-inspecting live state first. The exchange was already complete, so no preserved operation was
  published.

## Limits

- This is a single-session observation of the issue-plan author flow. The same pre-write gate and
  next-action handoff apply to the issue-review role by the shared exchange contract, but that role
  was not exercised here.
