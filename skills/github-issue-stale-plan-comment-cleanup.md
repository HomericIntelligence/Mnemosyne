---
name: github-issue-stale-plan-comment-cleanup
license: BSD-3-Clause
description: "Reconcile stale issue plan comments: remove obsolete authored comments after posting a canonical disposition, or repair a canonical plan comment in place when an automation loop executes it. Use when a plan cites a removed path, a deleted test, or a retired approval gate and the plan is still authoritative."
category: tooling
date: 2026-07-09
version: "1.2.0"
user-invocable: false
verification: verified-local
tags:
  - github
  - issue-comments
  - stale-plan
  - comment-cleanup
  - plan-comment-repair
  - removed-path
  - repair-in-place
  - false-positive-scan
  - architecture-review
  - gh-cli
  - issue-disposition
  - viewerDidAuthor
  - inference_service
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/github-issue-stale-plan-comment-cleanup.history"
history-cleanup-date: "2026-09-20"
---

# GitHub Issue Stale Plan Comment Cleanup

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-07-09 |
| **Objective** | Reconcile GitHub issues whose body still matches the current architecture but whose older plan/review/task comments describe stale work. Then either remove only obsolete authored comments after posting a current canonical disposition, or repair a canonical plan comment in place when an automation loop executes it. |
| **Outcome** | Successful against live example-org/inference-service issues #83 through #89: #83 and #85-#88 kept architecture-aligned issue bodies but obsolete June plan/review/task comments were removed; #84 was already closed and aligned; #89 was closed as superseded by the current digest-verified Enroot/SquashFS WardenRuntime validation path. |
| **Verification** | verified-local - live GitHub issue workflow was executed and read back; no CI was involved. |

Select one of two branches before you write:

- **Delete branch.** The comment is an obsolete artifact and a newer comment states the current
  position. Post the current disposition, then delete the obsolete authored comment.
- **Repair branch.** The comment is the canonical plan that an automation loop reads and executes.
  Deletion loses the product requirement. Repair the comment in place: remove only the stale
  acceptance evidence and keep the product change.

The repair branch has a higher false-positive rate. A token scan over plans finds the repair notes
that earlier passes added, because each note names the token that it removed. Classify each hit at
paragraph level against the live tree before you edit.

## When to Use

- A GitHub issue body has been updated to match the current architecture, but older comments still contain stale implementation plans, plan reviews, task breakdowns, or superseded notes.
- A canonical plan comment is the surface that an automation loop implements, and it cites a removed path, a deleted test module, a retired context, or a removed approval gate. Repair it. Do not delete it.
- A plan comment instructs an implementer to add a test kind, a CI gate, or a restriction that the repository removed as flaky or over-restrictive. Remove that criterion and keep the product requirement.
- The user explicitly says to remove existing plans, stale plan comments, or obsolete planning artifacts from issues.
- A plan comment is durable enough to mislead downstream implementers even when a newer comment says it is superseded.
- You need to decide whether an issue should stay open with a canonical disposition comment or close because the premise no longer matches the current architecture.
- You need a narrow, auditable cleanup that deletes only comments authored by the current user or bot identity and leaves issue bodies, unrelated comments, and the latest architecture-aligned comment intact.

## Verified Workflow

### Quick Reference

```bash
REPO=example-org/inference-service

# 1. Read current issue state before changing anything.
gh issue view 83 --repo "$REPO" \
  --json number,title,state,url,body,comments \
  --jq '{number,title,state,url,comment_count:(.comments|length)}'

# 2. List comments simply per issue for explicit ID review.
gh issue view 83 --repo "$REPO" --json comments \
  --jq '.comments[] | {id,author:.author.login,viewerDidAuthor,createdAt,firstLine:(.body|split("\n")[0])}'

# If REST numeric issue-comment IDs are needed for deletion:
gh api "repos/${REPO}/issues/83/comments" --paginate \
  --jq '.[] | {id,author:.user.login,created_at,firstLine:(.body|split("\n")[0])}'

# 3. Post the current canonical architecture-aligned disposition first.
gh issue comment 83 --repo "$REPO" --body-file /tmp/issue-83-current-disposition.md

# 4. Delete only reviewed obsolete authored comments by numeric issuecomment ID.
gh api -X DELETE "repos/${REPO}/issues/comments/<numeric-comment-id>"

# 5. Close only issues whose premise is superseded by the current architecture.
gh issue close 89 --repo "$REPO" --comment "Closing as superseded: <current architecture rationale>."

# 6. Verify live state after cleanup.
gh issue view 83 --repo "$REPO" --json number,title,state,comments \
  --jq '{number,title,state,comment_count:(.comments|length),comments:[.comments[].body]}'
```

### Detailed Steps

1. **Inspect applicable guidance and live issue state.** Read the architecture sections needed to judge whether the plan is stale. Use current issue comments to select deletion targets rather than relying on an old snapshot.

2. **Classify each issue before touching comments.** Decide whether the issue body is still architecture-aligned, already closed and aligned, or superseded by the current architecture. In the verified Inference Service run, #83 and #85-#88 were aligned but had stale June plan/review/task comments; #84 was closed and aligned; #89 was superseded by the digest-verified Enroot/SquashFS WardenRuntime validation path.

3. **Post one canonical current comment before deletion.** If the issue remains open, add a concise architecture-aligned disposition comment first. If the issue should close, post the rationale in the close comment. This preserves an audit trail before removing obsolete planning artifacts.

4. **Inspect exact IDs before the authorized deletion.** List comments per issue, inspect the author and first heading/body, and delete only comments that are both authored by the current identity (`viewerDidAuthor` or the known author) and clearly obsolete plan artifacts. Good deletion candidates are headings beginning `# Implementation Plan`, `## Plan Review`, `# Task #`, or an older superseded note. Keep the issue body, unrelated comments, comments by other authors, and the newest architecture-aligned disposition comment.

5. **Use simple per-issue listings, not clever candidate predicates.** A complex jq filter failed with `expected an object but got: boolean (false)` on #84/#89. The safer workflow is one issue at a time: list comments, review IDs, delete the reviewed obsolete IDs, then read back.

6. **Verify the live GitHub result.** Read each issue after cleanup. In the verified run, issues #83-#89 each had `comment_count` 1 after cleanup, and #89 read back as `CLOSED` after the close call. Also confirm the local source repo remains clean if the work was purely GitHub metadata.

### Repair in Place

Use this branch when the comment is a canonical plan that an automation loop executes.

1. **Edit only that comment.** Do not change the issue body, the labels, the state, or the product
   requirement. Change only the acceptance evidence.
2. **Bump the revision marker only where one exists.** Search the comment for a revision marker
   before you add or change one. Do not invent a revision marker.
3. **Classify every candidate citation against the live tree.** Use this table.

   | Citation in the plan | Classification | Action |
   | --- | --- | --- |
   | A pinned permalink at an exact commit, named as evidence | History | Keep. Do not edit. |
   | A live instruction, or an "existing file" target, for a path that no commit tracks | Defect | Repair: name the live owner, or write "Must be re-planned" and keep the intent. |
   | A path that the plan itself creates and that no commit tracks | New work | Keep. Do not repair. |
   | A sentence that says the item was removed, retired, or must not be restored | Accurate history | Keep. |
   | A review, disposition, or exchange comment that records a past review | History | Keep. Repair the plan, not the review. |

4. **Verify each absence before you treat it as a defect.** Run
   `git ls-files --error-unmatch <path>` and `git log --oneline --diff-filter=D -- <path>`. Name the
   change that removed the path in the repair note. Do not name a removal that you did not verify.
5. **Never edit a signed payload.** A signed exchange record holds fixed bytes. Leave the bytes
   unchanged and state in prose that the binding is stale.
6. **Add one short note.** State what you removed, state the rule or reason, and end the note with
   "Plan review must run again before implementation." A body edit invalidates a plan-review
   binding on that issue.
7. **Replace exactly once.** Assert that the old text occurs exactly one time in the live body
   before you write. A repair that matches zero or two times must stop.

### Reduce Scan False Positives

A token scan over a set of plan comments reports many false hits, because each earlier repair note
names the token that it removed. In a verified sweep, 356 line hits reduced to 134 candidates after
paragraph-level classification, and only 17 comments needed repair.

- Classify a hit at paragraph level, not line level. A hit is evidence, not an instruction, when
  any line in its paragraph carries note wording such as "removed", "retired", "not restored", or
  "do not add".
- A repair note wraps across lines. A line-level rule reports the notes that you added.
- Confirm that a cited path is absent before you remove its citation. Some paths are live: a
  similarly named test module, a symbol, or a runtime path can match the same token.
- Use `gh api --paginate --slurp` to read all comments on one issue. With `--paginate --jq`, the CLI
  writes one JSON document per page, so a parser that expects one array fails on issues with more
  than 100 comments and skips them without an error.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Supersede without deleting obsolete plan comments | Posted current architecture-aligned comments but left old plan/review/task comments visible | The older comments remained durable plan contracts and could still mislead downstream implementers despite a newer superseding note | If the user says remove existing plans, post the current canonical comment first, then delete obsolete authored plan artifacts |
| Delete broadly by topic | Considered removing all comments touching the stale plan area | This risks deleting issue bodies, unrelated comments, comments by other authors, or the newest disposition comment | Deletion must be narrow and auditable: authored by the current identity plus clearly obsolete headings/content |
| Use a complex jq candidate predicate | Tried to discover cleanup candidates with a compound jq predicate | It produced `expected an object but got: boolean (false)` on issues with different comment shapes (#84/#89) | Prefer simple per-issue comment listing and explicit ID review before deletion |
| Leave a stale plan comment because a newer comment supersedes it | Treated supersession as enough cleanup | Old issue plan comments are still plan contracts; if they contradict the architecture doc or issue body, keeping them visible can misdirect implementers | Remove obsolete authored plan comments after preserving a canonical current disposition |
| Close a superseded issue without rationale | Would have marked the issue closed but not explained the architectural replacement | Readers would not know whether the issue was completed, invalid, or superseded | Close with a reasoning comment that names the current architecture path and why the old premise no longer applies |
| Treat every token-scan hit as a defect | Counted each line that matched a removed-path token as a plan defect | Most hits were the repair notes that earlier passes added, pinned evidence permalinks, and negative instructions; only 17 of 80 comments needed repair | Classify at paragraph level against the live tree; a hit is evidence until you prove it is an instruction |
| Delete a plan comment that an automation loop executes | Removed the whole stale plan comment after posting a note | The product requirement was lost, and the loop had no plan to implement; a rewrite lost the approved structure | Repair the plan comment in place: remove only the stale acceptance evidence and keep the product change |
| Remove a pinned permalink as a stale citation | Treated a `blob/<sha>/<path>` evidence link as a live target and removed it | The permalink was accurate history at a fixed commit, and the removal destroyed the provenance of a past decision | A path at an exact commit that a commit tracks is evidence. Confirm absence against the live tree before you remove a citation |
| Parse `gh api --paginate --jq` output as one array | Piped all comment pages through a single `jq` expression | The CLI emits one JSON document per page, so an issue with more than 100 comments produced a parse error and was skipped without a failure in the run summary | Use `gh api --paginate --slurp` and merge the pages, or fail the run when a page does not parse |
| Edit a review comment or a signed payload to remove a stale citation | Repaired the review comment that recorded a past review, or changed bytes inside a signed exchange record | The review comment is history, so the edit rewrote the record of a past review; the signed bytes no longer verify | Repair the plan comment only. Leave review comments as history and declare a signed binding stale in prose |

## Results & Parameters

### Citation Classification

Apply this rule to each citation that a plan comment carries before you change it.

| Citation | Meaning | Action |
|---------|---------|--------|
| A path at an exact commit, named as evidence | History at a fixed point | Keep. Do not edit. |
| A live instruction or an existing-target citation for a path that no commit tracks | Defect | Repair: name the live owner, or write "Must be re-planned" and keep the intent. |
| A path the plan creates and that no commit tracks | New work | Keep. |
| A sentence that says the item was removed, retired, or must not be restored | Accurate history | Keep. |
| A review, disposition, or exchange comment | Record of a past review | Keep. Repair the plan, not the review. |
| A signed exchange payload | Fixed, verified bytes | Keep byte-intact; declare the binding stale in prose. |

### Plan Repair Rule

Change a plan comment only when all of these are true:

- The comment is the canonical plan that an automation loop reads and executes.
- The cited path, test, context, or gate is absent from the live tree, verified with `git ls-files --error-unmatch` and `git log --diff-filter=D`.
- The citation is an instruction or an existing-target reference, not a permalink, a new-work path, a negative instruction, or accurate history.
- You can name the live owner or write "Must be re-planned" without inventing a replacement layout.

Keep the product requirement, the labels, the state, the assignees, and the milestones.

### Deletion Candidate Rule

Delete a comment only when all of these are true:

- The comment is authored by the current account or known automation identity (`viewerDidAuthor` is true, or the REST/GraphQL author is the expected user).
- The comment is clearly an obsolete plan artifact, such as a heading beginning `# Implementation Plan`, `## Plan Review`, `# Task #`, or an older superseded note.
- A newer canonical architecture-aligned disposition comment is already present, or the close comment will preserve the current rationale.
- The numeric issuecomment ID was reviewed explicitly before the `gh api -X DELETE` call.

Keep the comment when any of these are true:

- It is the issue body or the latest current disposition comment.
- It was authored by someone else.
- It contains unrelated discussion, live evidence, or unresolved questions.
- You are not certain it is obsolete.

### Commands That Worked

```bash
# Readback before and after cleanup.
gh issue view <n> --repo example-org/inference-service \
  --json number,title,state,url,comments --jq '<simple per-issue jq>'

# Post superseding/current comment.
gh issue comment <n> --repo example-org/inference-service --body-file /tmp/<issue-comment>.md

# Delete reviewed obsolete comment by numeric issuecomment id.
gh api -X DELETE repos/example-org/inference-service/issues/comments/<id>

# Close the superseded issue with rationale.
gh issue close 89 --repo example-org/inference-service --comment "<reasoning comment>"
```

### Verified Inference Service Disposition

- #83 and #85-#88: issue bodies were architecture-aligned; obsolete June plan/review/task comments were removed after posting a current architecture-aligned comment.
- #84: already closed and architecture-aligned; cleanup readback confirmed the remaining comment state.
- #89: Podman development-image cache plan was superseded by the digest-verified Enroot/SquashFS WardenRuntime validation path; closed with rationale.
- Verification readback: comment count was 1 for issues #83-#89 after cleanup; #89 state was `CLOSED`; the Inference Service worktree had clean `git status`.

### Related Skills

- `planning-check-already-shipped-before-planning` - verify whether issue premises are stale before planning implementation work.
- `verify-issue-premise-against-code-before-planning` - grep live code and enumerate all matching sites before trusting issue narration.
- `documentation-github-issue-final-report-live-body` - rewrite public GitHub bodies/comments into coherent final reports and sanitize durable public artifacts.
- `stale-plan-already-resolved` - verify stale point-in-time plan artifacts against current `origin/main` before applying them.
- `forge-exact-byte-comment-publication` - publish or PATCH a canonical comment with exact bytes and keep one comment per role.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| Inference Service | Issues #83-#89 architecture cleanup | Verified-local/live GitHub workflow. Used current AGENTS/README/design-doc context plus live `gh issue view`; posted canonical comments, deleted only obsolete authored plan artifacts, closed #89 as superseded, and confirmed comment counts/state by readback. |
| A multi-repository automation loop | Repair of canonical plan comments that cited removed paths | Verified-local. A token scan over plan comments found many hits. Paragraph-level classification against the live tree reduced them to a small set of real defects. Each repair was an exact-once replacement on the plan comment only, with a revision bump where a marker existed and a note that ends "Plan review must run again before implementation." No label, state, or product requirement changed. A final sweep confirmed that no plan comment still instructs work against a removed path. No repository file was written. |
