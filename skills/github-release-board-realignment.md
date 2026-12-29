---
name: github-release-board-realignment
description: "Realign a whole GitHub repository board when a release calendar changes after issues and PRs are already milestoned. Use when: (1) a release schedule is restated and hundreds of items must move between milestones, (2) already-milestoned members must be re-classified under restated scope rules by topical ownership, not token mention, (3) milestone titles and due dates change but assignments must survive, (4) the sweep must cover pull requests, which `gh issue list` never returns, (5) the board must end with zero unassigned items and stay that way as automation adds work, (6) the campaign is live and the board must be re-swept at state-change boundaries, (7) the release-vehicle PR is left unassigned by default, (8) support lanes keep board consistency without merge, tag, or publish rights, (9) an epic body roster must be narrowed to one release milestone by moving non-member issues off the epic, or (10) a multi-release campaign tracker closes and its open items move into per-release tracker epics, or (11) a release cut has a frozen keep set from an earlier triage and new unassigned issues match its theme."
category: tooling
date: 2026-12-28
version: "1.4.0"
license: BSD-3-Clause
user-invocable: false
tags: [github, milestone, release-board, triage, gh-api, bulk-edit, catch-all, tracker-epic, due-date, realignment, live-campaign, release-vehicle, read-only-support-lane, epic-roster, milestone-scoping, checkbox-sync, campaign-tracker, tracker-retirement, cross-reference, milestone-correction, frozen-keep-set, unassigned-sweep]
---

# GitHub Release Board Realignment

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-28 |
| **Objective** | Move an entire open-issue and open-PR board onto a restated release calendar without losing existing assignments, silently dropping items, or leaving new arrivals unswept. Re-classify already-milestoned members when the owner restates cut scope rules. Narrow a tracker epic to one release milestone when directed. Close a multi-release campaign tracker by moving its open items into per-release tracker epics. |
| **Outcome** | Operational. One realignment pass retitled and re-dated 5 milestones, created 8 more, swept ~700 issues and ~21 PRs across 13 milestones, verified zero unassigned in both sets, and absorbed a dozen automation-created arrivals on a re-sweep. A later pass re-classified a 270-member release cut under restated scope rules and moved 32 members across two destination cuts with zero failures. A live campaign was then kept consistent at every state-change boundary (arrivals, verdicts, merges, cut), with the release-vehicle PR deliberately left unassigned and every milestone-linked PR assigned by linked issue. An epic roster was narrowed to a single follow-up milestone: non-member body references were removed, only target-milestone references remained, and a concurrent close was reconciled on readback. A multi-release campaign tracker was then closed after its open items moved into the matching per-release epics, a missing destination tracker was created, closed-milestone items were reassigned, and a promotion epic was redirected to the live epics. |

## When to Use

- The owner restates a release calendar (new versions, splits, or dates) after
  milestones already exist and carry members.
- A large open-issue set is mostly or partly unmilestoned and must be mapped
  onto a new calendar in one pass.
- A release cut carries a frozen keep set from an earlier triage, and new
  unassigned issues match its theme.
- Milestone titles change while their membership must survive unchanged.
- Automation or other actors keep opening issues and PRs during the realignment,
  so a single sweep cannot be the last check.
- A release campaign is live and advancing: PRs arrive, verdicts flip, GO PRs
  merge, the promotion vehicle opens or merges, and the cut begins. Re-sweep at
  each boundary instead of trusting one start-of-campaign pass.
- A team uses one tracker epic per milestone and needs transfer history recorded
  without rewriting prior scope.
- The owner restates cut scope rules (a lane, engine feature, or model family
  defers to a later cut) and already-milestoned members must be re-classified
  against the new rules.
- The owner narrows a tracker epic to one release milestone and directs that
  every issue outside that milestone move off the epic.
- A campaign tracker spans several release milestones and the owner directs its
  closure, so its open items must move into per-release tracker epics.

## Verified Workflow

### Quick Reference

```bash
# Retitle + re-date keeps every member: milestones bind by number, not title.
gh api -X PATCH repos/OWNER/REPO/milestones/NUM \
  -F title="v0.3.x" -F due_on="2026-11-13T12:00:00Z" --jq '.title,.due_on'

# Verify coverage in BOTH sets; gh issue list never returns PRs.
gh issue list --state open --limit 1000 --json milestone \
  --jq '[.[] | select(.milestone == null)] | length'
gh pr list --state open --limit 100 --json milestone \
  --jq '[.[] | select(.milestone == null)] | length'
```

### Suggested Approach

Sequence the pass as four stages; each has its own failure mode.

1. **Change the calendar, not the membership.** Existing milestones are bound
   by numeric ID. `PATCH` title and `due_on` keeps every assignment; only
   create new milestones, never delete-and-recreate one that has members.
   After a retitle, resolve the milestone by its new title: `gh issue edit
   --milestone "<title>"` matches titles, so do membership edits after the
   rename.
2. **Sweep unassigned items with ordered rules on title plus labels.** Fetch
   every open issue once (`--limit 1000` or paging), then bucket in priority
   order: explicit ID pins > typed labels > title prefix tokens > keyword
   family > a catch-all milestone. The catch-all milestone (for example a
   late "triage" cut) is load-bearing: without it, unmatched items stay
   unassigned and the board lies. Title prefixes matter because labeled rules
   alone miss items like a `[bug]:`-titled issue that carries no `bug` label.
3. **Sweep PRs separately and classify by linked issue.** PRs are invisible to
   `gh issue list`. Milestone an open PR only when its body or branch references
   an issue that is itself in the milestone: the milestone is the issue backlog
   the release closes, so a PR inherits the milestone of the issue it closes.
   Leave the release-vehicle PR (e.g. a "Promote main into the cut" PR)
   unassigned by default: it is the release lane's artifact, not a backlog
   member — landing it in the milestone misrepresents the cut's scope and can
   pin the milestone open. Verify the vehicle is elsewhere on the record
   (release thread, release notes) before leaving it unassigned.
4. **Verify, then re-verify at state-change boundaries.** Print per-milestone
   counts and the two zero-unassigned queries, fix any misses, and re-run the
   queries. A live release campaign is not one pass: issue and PR arrivals,
   verdict labels, merges, and promotion events keep moving the board. Re-verify
   after each boundary (GO/NO-GO verdicts firing, merges landing, the release
   vehicle opening or merging, the cut beginning), assign arrivals by their
   linked issue, and re-run the two queries.

Record every move set (ID → milestone) in a file before applying it; apply
with per-item failure capture instead of aborting the batch.

### Respect a frozen release keep set

When an earlier triage reduced a release milestone to a fixed keep set, a
theme match is not an admission rule for an unassigned issue.

1. **Use the keep set as the membership authority.** The milestone description
   sets the theme. The triage record sets the membership. Put an unassigned
   issue that matches a frozen milestone's theme in the catch-all milestone or
   its next theme match, not in the frozen milestone.
2. **Show the count delta before any addition.** Report the current count and
   the count after the addition, and let the owner expand the keep set. A
   release cut that an owner reduced to keep a near-due window small does not
   absorb new theme matches by default.
3. **Refresh the unassigned set after approval and before the write loop.** An
   issue that arrived during review joins the same pass and takes the same
   rules.
4. **Set-diff an unexpected count after the sweep.** A frozen milestone can hold
   more members than the recorded keep set because a new issue arrived already
   carrying that milestone. Compare the live members against the keep set,
   report the extras, and leave them in place unless the owner directs a move.
   Do not count them as sweep assignments or treat the difference as a failed
   edit.

### Keep support lanes read-only

A support lane's authority is board consistency and read-only verification:
assign PRs to milestones, verify the zero-unassigned queries, post readbacks,
and keep the record current. It never reviews, labels, merges, tags, or
publishes. The release owner and its review/release lanes hold every
state-changing action. If the board drifts, fix the assignment, verify, and
report — do not substitute for the owner, and do not close or tag anything
from this lane.

### Classify members for a scope transfer

Re-classifying already-milestoned members against restated scope rules is a
decision pass, not a keyword sweep. A keyword-family rule that buckets on
token presence alone mis-sorts members that merely mention the deferred
subject. Apply these rules in order:

1. **Scan with untruncated bodies.** A first classification scan over length-capped
   body fields (list previews or snippet truncation) silently misses members whose
   token appears past the cap. Run the same member query with full, untruncated
   bodies before applying, and reconcile the two result sets. A measured pass found
   six additional candidates only on the untruncated re-scan.
2. **Read the match context for every hit.** A member belongs to the destination
   cut only when it is about the deferred subject. Incidental mentions stay:
   rollout-target lists, incident examples, revision-pin tables, cluster-id
   enumerations, and mechanism descriptions that name the subject once. Print the
   surrounding text of every match and decide on that context, not on hit count.
3. **Consumer-scoped markers keep shared mechanisms in place.** A member whose
   body scopes a shared mechanism to a named consumer only (for example "these
   source requirements apply to the consumer only; the shared mechanism keeps its
   existing general scope") stays when the consumer family defers. Only
   family-owned members — enablement, qualification, staging, pinned images and
   configuration, and the family epic — move with the family.
4. **Verify member counts as a sum.** Record before counts per milestone, apply
   the move set, then check that every destination gained exactly the moved count
   and the source lost exactly that count before running the zero-unassigned
   queries. A re-scan of the residual source membership for the deferred tokens
   confirms that every remaining mention is a verified incidental one.

Supporting detail, including the measured floor of this pass, is in
[github-release-board-realignment.notes.md](github-release-board-realignment.notes.md).

### Tracker epics and due dates

- One tracker epic per milestone, labeled so dispatch automation skips it, in
  its own milestone. The body holds the roster, ordering, closure condition,
  and a deferral section. Transfers between milestones are recorded as body
  sections; do not silently delete roster lines; GitHub renders the milestone
  progress bar from assignment, and the body is the explainable record.
- GitHub issues have no per-issue due-date field. The milestone `due_on` is
  the date of record; repeat the date in the tracker body text.
- A past due date marks the milestone overdue in the UI. That can be a
  deliberate "cut this now" signal, but set it deliberately and tell the
  owner, not by accident.
- If a transfer supersedes a dated operator direction recorded in the tracker
  epic body, reconcile the epic in the same pass: post a supersession comment
  that names the new direction date and the full move list, rewrite the affected
  body section to record which members moved and which stayed, and retitle the
  epic when its title asserts the superseded scope. An unreconciled epic keeps
  claiming the transferred scope and the release plan lies.

### Narrow a tracker epic to one milestone

When the owner directs that issues outside a milestone move off an epic, use
the milestone assignment as the membership rule. Open or closed state, section
name, and checkbox state do not decide membership.

1. **Read the body roster and the live milestone of each issue.** The GitHub
   sub-issues API can return an empty node list while the body checklist is the
   operative membership record. Do not report "no child issues" from the API
   alone.
2. **Scan every `#N` reference in the body, not only the roster lines.**
   Headers, status paragraphs, and deferral notes can carry links to issues
   outside the target milestone.
3. **Remove the non-matching references when the direction is "off the epic".**
   Keep every issue whose milestone matches the target milestone, including
   closed ones. Remove non-matching roster lines and prose references from the
   body. This differs from a milestone transfer inside one epic, where the body
   sections keep a transfer record: for an off-epic removal, post a dated
   supersession comment with the full removed list grouped by destination
   milestone instead of keeping moved-off links in the body.
4. **Verify the final body against live state.** Check that every remaining
   issue reference resolves to the target milestone. Sync each retained
   checkbox to live issue state, then re-read state after the body write and
   correct any checkbox that changed during the edit.

### Close a multi-release campaign tracker

When the owner directs closure of a campaign tracker that spans several
releases, move its open items into the tracker epic for each live release
milestone. Do not close the tracker while an open item has no live release epic.

1. **Inventory all open items, not only formal sub-issues.** Read every issue
   reference in the tracker body and linked epics, then read live state and
   milestone for each item. Formal sub-issues can be few or absent while the
   body roster and related epics name many open items.
2. **Correct items on closed or stale milestones before transfer.** An open
   item attached to a closed milestone has no live destination. Use the owner
   priority or the release plan to assign it to a live release milestone.
   Record the old and new milestones.
3. **Ensure each destination milestone has one tracker epic.** If a live
   destination milestone with open items has no tracker epic, create it with
   the full open milestone roster, its milestone, and labels that make
   dispatch automation skip it. Do not attach its items to a different release
   epic.
4. **Record the transfer in the destination epics.** Add each open item to the
   matching roster section and a dated in-transfer section that names the
   source tracker. Keep existing roster lines and do not duplicate an item
   already listed. Set each checkbox to live issue state.
5. **Update live trackers that name the source tracker.** Search open epics
   for the closing tracker ID. Replace delivery-owner references with links to
   the live per-release epics, and mark the closed tracker line only after its
   work moved. A remaining owner pointer to a closed tracker hides unfinished
   work.
6. **Close the source tracker with a disposition record.** Add a dated closure
   note to the body and a comment that groups transferred items by destination
   epic, names completed and historical records, and lists milestone
   corrections. State the limit: a tracking transfer does not prove live
   qualification, capacity, or production activation.

### Housekeeping on arrival

Mid-sweep arrivals sometimes self-declare scope (a new issue that names its
target version in the title, or a PR opened against an existing milestone's
issue). Assign by that declaration and cross-link overlapping work instead
of closing either side; the linkage is the conflict-resolution record.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| `gh milestone create` | The `gh` CLI milestone subcommand. | Not present in the installed CLI version. | Keep a REST fallback: `gh api repos/OWNER/REPO/milestones -F title=... -F due_on=... -F state=open`; extract the number for later edits. |
| Midnight-UTC due dates | `due_on="YYYY-MM-DDT00:00:00Z"`. | The rendered milestone showed one day earlier than the intended date (display-zone conversion against midnight). | Set `due_on` with a midday-UTC time (for example `T12:00:00Z`) and read back the displayed date. |
| Single combined sweep | Sweep open issues once and report zero unassigned. | Unassigned PRs remained; `gh issue list` excludes PRs, so the board looked complete while wave PRs were unmilestoned. | Run both zero-unassigned queries (issues and PRs) after every pass; sweep PRs separately in the same batch. |
| Label-only bucket rules | Bucket by labels only. | A real defect with a `[bug]:` title prefix and no label fell into the catch-all. | Order rules as pins > labels > title prefixes > keywords > catch-all; the prefix pass catches unlabeled-but-titled items. |
| Snippet-field classification scan | Classify already-milestoned members from length-capped body snippets. | The scan missed members whose token appears past the cap; the same query with untruncated bodies found additional candidates, so the move set was silently incomplete. | Re-run the classification scan with full untruncated bodies and reconcile both result sets before applying; a keyword hit is ownership only when the member is about the deferred subject. |
| Sweep once, then trust the board | One combined sweep at campaign start and no re-check. | New PRs and issues arrived after the sweep, and the GO milestone went to 0 without the release vehicle or the support lane being kept consistent. | Re-sweep at every state-change boundary in a live release campaign — arrivals, verdict flips, merges, promotion events — not only at the start. |
| Assign the release-vehicle PR to the milestone | Milestone the “Promote main into the cut” PR because it names milestone issues. | The vehicle is the release lane's artifact; landing it in the milestone misrepresents scope and can pin the milestone open. | Leave promotion/release-vehicle PRs unassigned; assign only milestone-linked PRs by body reference. |
| Support lane merges, labels, or tags to “help” | A support/coordination agent arm-merges or tags PRs to close the campaign. | A support lane has no release authority; a wrong merge starts or stops a release it must not touch. | Keep support lanes read-only: assign, verify, report. Every state-changing action belongs to the release owner and its lanes. |
| Roster via the sub-issues API | Read the sub-issues field to find the epic children. | The API returned zero nodes while the issue body held the operative roster. | Treat the body checklist as the membership record and report that the API list is empty. |
| Prune only checklist lines | Removed non-matching `- [ ] #N` lines but left header, status, and deferral references. | Residual `#N` references still pointed to issues outside the target milestone. | Scan every `#N` reference in the body and verify the milestone of each remaining reference. |
| One-time checkbox snapshot | Wrote checkboxes from the state read before the body edit. | An issue closed during the edit; readback showed one stale checkbox. | Re-read live issue state after the body write and update changed checkboxes. |
| Sub-issues-only inventory | Read the campaign tracker's formal sub-issues as the complete open work list. | Only two open items were formal sub-issues while the body and related epics named more than thirty open items; closure would have orphaned most of the work. | Inventory every issue reference in the tracker body and linked epics, then resolve live state and milestone for each item. |
| Transfer by stale milestone | Mapped open items to the tracker epic named by their attached milestone. | Two open items were still attached to a closed patch milestone, so their destination had no live release epic. | Reassign each open item to a live release milestone before transfer and record the correction. |
| Close with a dead owner pointer | Closed the campaign tracker without updating an open promotion epic that named it as delivery owner. | The promotion epic still sent readers to the closed tracker for unfinished work. | Search open trackers for the closing tracker ID and replace owner references with the live release epics in the same pass. |
| Re-inflate a frozen release by theme | Moved 24 unassigned CI/test issues into a 71-item release cut because the milestone description named that theme. | The cut would reach 95 on its due date and undo the prior triage. | A frozen keep set is membership authority; send theme matches to the catch-all, show the count delta, and add only when the owner expands the set. |
| Count mismatch after a sweep | Expected the frozen cut to hold its recorded 71 members; it held 72 after a successful sweep. | One new issue arrived already carrying the cut; all sweep edits were correct. | Set-diff the live members against the keep set to find late arrivals; report them and leave them in place. |

## Results & Parameters

### Configuration

```yaml
bucket_rule_order:
  - explicit ID pins            # operator-directed placements
  - typed labels                # type: bug, documentation, type: design, ...
  - title prefix tokens         # "[bug]:", "test:", "[docs]" without labels
  - keyword families            # ci/test, docs, access/edge, perf/capacity
  - catch-all milestone         # never leave an item unmilestoned
due_on_format: "YYYY-MM-DDTHH:MM:SSZ  # use midday UTC; read back the date"
scope_transfer_scan:
  bodies: full_untruncated      # re-scan with untruncated bodies; reconcile both sets
  ownership: about_the_subject  # read match context; incidental mentions stay
  consumer_marker_stays: true   # shared mechanisms keep general scope on family deferral
epic_scope_prune:
  membership_rule: milestone_assignment
  reference_scan: all_body_hash_refs   # not only checklist lines
  off_epic_record: dated_supersession_comment
  checkbox_sync: re_read_after_write
campaign_tracker_close:
  inventory: all_body_and_linked_refs   # not only formal sub-issues
  destination: live_milestone_epic      # fix closed or stale milestones first
  missing_epic: create_from_milestone_roster
  records: destination_roster_and_in_transfer_sections
  references: replace_closed_owner_pointers
frozen_keep_set:
  theme_match: not_admission        # frozen membership needs owner approval
  default_destination: catch-all
  late_arrival_check: set_diff_vs_keep_set
```

### Expected Output

- Every open issue assigned to exactly one milestone; both zero-unassigned
  queries return `0`.
- Per-milestone open/closed counts that sum to the board totals.
- New arrivals classified on re-sweep by linked-issue milestone; a mistake
  found on review is moved and re-verified, not described as covered.
- A frozen release cut changes count only by owner-approved additions; a late
  issue that already carries the cut is reported separately.
- One tracker epic per milestone; transfer notes recorded on the bodies.
- A scope transfer leaves every residual token mention in the source cut
  verified as incidental, and the tracker epic reconciled to the new direction.
- A narrowed epic references only issues assigned to its target milestone, with
  live checkbox state and a dated comment that records the removed set.
- A closed campaign tracker leaves every open item in a live per-release epic,
  every cross-reference points to a live owner, and a dated closure comment
  records the disposition without a qualification claim.

## Verified On

List the projects in which you tested this skill:

| Project | Context | Details |
| --------- | --------- | --------- |
| Large internal inference-platform repository | Three-pass realignment of ~700 issues and ~21 PRs onto a restated 13-cut calendar, 2026-10-23/24 | Measured pass detail in [github-release-board-realignment.notes.md](github-release-board-realignment.notes.md) |
| Large internal inference-platform repository | Scope-rule restatement audit of a 270-member release cut; 32 member moves to two deferred cuts, zero failures; counts verified before and after, 2026-11-16 | Measured pass detail in [github-release-board-realignment.notes.md](github-release-board-realignment.notes.md) |

| Large internal inference-platform repository | Live release campaign, 2026-12-19 to 2026-12-21; board re-swept at every state-change boundary (arrivals, verdicts, merges, cut); release-vehicle PR intentionally unassigned; board drained to 0 open and the release published | Measured pass detail in [github-release-board-realignment.notes.md](github-release-board-realignment.notes.md) |
| Large internal inference-platform repository | Epic roster narrowed to one follow-up milestone: 61 non-member references removed, 14 target-milestone references kept, concurrent closes reconciled on readback, 2026-12-27 | Measured pass detail in [github-release-board-realignment.notes.md](github-release-board-realignment.notes.md) |
| Large internal inference-platform repository | Multi-release campaign tracker closed after one missing release epic was created with its full roster, two open items moved off a closed milestone, five existing release epics updated, and a promotion epic redirected to live epics, 2026-12-28 | Measured pass detail in [github-release-board-realignment.notes.md](github-release-board-realignment.notes.md) |
| Large internal inference-platform repository | Unassigned sweep of 153 issues onto a release train with one frozen 71-item cut; 90 epic children inherited the parent milestone; 24 theme matches held at the catch-all by owner choice; late arrival reconciled at 71 to 72, 2026-11-30 | Measured pass detail in [github-release-board-realignment.notes.md](github-release-board-realignment.notes.md) |

## References

- [audit-epic-sequencing-milestone-attachment.md](audit-epic-sequencing-milestone-attachment.md) — one known child list into one fresh milestone; this skill covers the repo-wide re-map of an existing board, retitling, PR sweep, and re-sweep of arrivals.
- [github-issue-blockedby-bulk-linking.md](github-issue-blockedby-bulk-linking.md) — bulk GraphQL issue-dependency linking once the board is aligned.
