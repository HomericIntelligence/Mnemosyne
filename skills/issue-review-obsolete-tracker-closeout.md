---
name: issue-review-obsolete-tracker-closeout
description: "Independently review an issue plan whose disposition is an obsolete-tracker closeout for a dated release-checklist issue. Use when the target date has passed, the plan changes no code, every checklist item maps to an open owner epic, release/tag/milestone absence and repository incompleteness claims cite a base commit, and an open pull request cites the issue as a requirements source."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - issue-review
  - plan-review
  - obsolete-tracker
  - release-checklist
  - closeout
  - owner-epic
  - base-commit
  - review-exchange
  - closing-references
  - milestone-absence
  - stale-tracker
---

# Issue Review: Obsolete-Tracker Closeout Plan

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Return a defensible GO or NO-GO for an issue plan that recommends closing a dated release-checklist tracker as obsolete while the checklist items stay incomplete in open owner epics. |
| **Outcome** | Successful. One independent round-1 review re-derived every plan claim from forge and repository evidence at the named base commit and delivered GO with zero findings. |

A dated release-checklist issue is a coordination container, not a code specification. It becomes an
obsolete tracker when its target date has passed, no matching release, tag, or milestone exists, and
every checklist item still lives in an open owner record. The closeout plan changes no file. Treat
its evidence section as a claim set and re-derive each claim before the verdict.

Do not conflate three closeout branches:

| Closeout branch | Tracker state | Review focus |
| ------- | ------- | ------- |
| Premise-false | The reported defect never existed on the default branch | Branch provenance and history of each premise token |
| Already satisfied | The requested behavior holds at the base commit | Delivery ancestry and test evidence |
| Obsolete tracker | The container is stale; every item is incomplete and owned elsewhere | Absence of a target release or milestone, liveness of each owner record, incompleteness evidence at the base commit |

The obsolete-tracker branch never calls incomplete items "already satisfied". The work is alive in
its owner records; the tracker is the stale artifact.

## When to Use

- You are the independent reviewer of a canonical issue plan whose named disposition is
  close-as-obsolete for a dated release-checklist issue.
- The target date has passed, the plan changes no repository file, and it maps each checklist item
  to an open owner epic or owner issue.
- The plan cites release, tag, or milestone absence; epic snapshot counts; and repository
  keyword-absence checks at a named base commit.
- An open pull request cites the issue as a requirements source. You must decide whether closure
  loses work.
- The default branch has moved past the plan's named base commit while the review runs.

## Verified Workflow

### Quick Reference

```bash
# 1. Bind the plan base to the default-branch lineage.
git cat-file -t <base-sha>
git merge-base --is-ancestor <base-sha> origin/<default-branch> && echo ancestor

# 2. Verify absence of the target release, tag, and milestone.
gh release list --repo <owner>/<repo> --limit 20
git ls-remote --tags origin | grep -E 'refs/tags/.*(beta|<major>\.0)'
gh api repos/<owner>/<repo>/milestones --jq 'length'

# 3. Verify each owner record is open and matches the item.
for n in <owner-record-numbers>; do
  gh api repos/<owner>/<repo>/issues/$n \
    --jq '{number: .number, state, title, labels: [.labels[].name]}'
done
gh api repos/<owner>/<repo>/issues/<epic> --jq .body | grep -inE 'snapshot|[0-9]+ of [0-9]+'

# 4. Verify the incompleteness evidence at the named base commit.
git show <base-sha>:<doc-path> | sed -n '<start>,<end>p'
git grep -rni '<feature-keyword>' <base-sha> -- . ':!vendor' ':!build' > <hits-file>
wc -l <hits-file>

# 5. Separate a prose citation from a real closing link.
gh pr view <pr> --repo <owner>/<repo> --json state,body,closingIssuesReferences \
  --jq '{state, closing: [.closingIssuesReferences[].number], body: .body}'
```

### Suggested Approach

1. **Select the obsolete-tracker branch first.** Confirm that the issue is a checklist container
   and not a defect report or a feature request. The plan must state that the items are incomplete
   and that closing the tracker keeps them alive in open owner records. Reject a plan that marks
   incomplete items satisfied, and reject a plan that fabricates a code change from a checklist
   body; see [automation-loop-exclude-epic-roadmap-issues](automation-loop-exclude-epic-roadmap-issues.md).

2. **Re-derive the absence claims.** List the releases and confirm that no release matches the
   target version, and that the latest release is a different, older version. List the tags and
   read every pattern hit: a version substring can match another tag, for example a `1.0` pattern
   matches `v0.1.0`. Query the milestone count; zero milestones supports a tracker that no
   milestone owns. When the repository roadmap names milestones as the living tracker, cite that
   statement as evidence that the issue is an abandoned milestone substitute.

3. **Confirm the issue record and the owner records.** Read issue state, creation date, labels,
   milestone, assignee, and comment count. After plan publication, the only comment is the
   canonical plan. Then read every owner epic or issue that the plan cites: it must be open, and
   its title must match the checklist item. Compare the plan's snapshot counts with the epic body
   (for example `Snapshot completion: 2 of 9 issues`). Confirm that the umbrella epic stays open.
   When a predecessor issue that the tracker was separated from has closed, verify the closure date
   and that the separation purpose is spent.

4. **Re-run the repository claims at the named base commit.** Read the cited document rows from
   the base commit. Run the keyword search with the plan's exclusion list and count the hits; do
   not read `$?` after a pipeline into `head`, because the pipeline returns the exit status of the
   last command. Read any remaining hits and classify them as unrelated metrics or operations text.
   Confirm that the base commit exists and is an ancestor of the default branch. When the default
   branch moved after plan publication, keep the content verification bound to the named base
   commit. Target-branch movement is not identity drift under the issue-exchange contract.

5. **Adjudicate a related pull request's citation.** A pull request body can name the issue as a
   requirements source and still carry no closing link. Read `closingIssuesReferences`. An empty
   list together with prose such as "does not close these issues" means issue closure loses no
   work and needs no code action. Record that adjudication in the review visible content, and do
   not require a pointer note on the pull request. When the pull request lists the issue in
   `closingIssuesReferences`, evaluate that merge dependency instead. Use
   [pr-drive-post-merge-closeout-steps](pr-drive-post-merge-closeout-steps.md) for the closing-link
   proof and
   [github-issue-workflow-and-preflight-gates](github-issue-workflow-and-preflight-gates.md) for
   the preflight pattern.

6. **Keep closure authority and open decisions outside the plan.** Only the issue author or a
   maintainer can close the issue. The tracker location (milestones against epics) is a
   repository-owner decision. The plan must state these boundaries, and the review must not close,
   label, or edit the issue. Return the disposition as a recommendation.

7. **Apply the review-exchange contract.** Build the snapshot only with the canonical snapshot
   producer, run `inspect`, prepare one round-1 reviewer assessment, take a fresh snapshot,
   prepare the identical operation again, publish only that operation, read back, and verify the
   publication. Record the N/A sections: no code change means language, test, security, migration,
   rollout, and rollback checks do not apply; no code added or removed means simplification review
   does not apply. Return GO with zero findings when every claim holds and coverage is complete.
   Otherwise raise a required finding that names the wrong claim and the corrected evidence.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Count a version-substring tag hit as the target release tag | Grepped the tag list for `1.0` and treated the hit as a target-version tag | The hit was a different version tag whose text contained `1.0` | Read each tag ref and compare the full version; a substring hit is not a target release tag |
| Read `$?` after piping the keyword search into `head` | Used the pipeline exit status to claim zero or nonzero matches | The pipeline exits with the status of the last command, not the search | Run the search unpiped or count matches in a file before you conclude absence |
| Treat a prose requirements citation as a closure blocker | Saw an open pull request name the issue as a requirements source and prepared a NO-GO | The pull request listed no closing reference and stated that it does not close the issue | Read `closingIssuesReferences`; an empty list with a no-close statement means closure loses no work |
| Reject the plan because the default branch moved | Compared the base commit against the current default-branch tip and called the evidence stale | The base commit held when the plan was published, and every repository claim verified at that base | Bind content claims to the named base commit; default-branch movement is not identity drift |
| Call incomplete items "already satisfied" | Read the close recommendation and described the four items as done | The plan classified the tracker as obsolete with all items incomplete and tracked in open epics | Keep the branch precise: incomplete items with open owner records, not an already-delivered closeout |

## Results & Parameters

### Decision Table

| Check | Required evidence | Result |
| ------- | ---------------- | ------ |
| Release absence | No release matches the target version; the latest release is an older version | Supports the obsolete tracker |
| Tag absence | No tag matches the target version after you read each pattern hit | Supports the obsolete tracker |
| Milestone absence | Milestone list count is zero, or no matching milestone exists | Supports the obsolete tracker |
| Owner records | Every checklist item maps to an open owner epic or issue with a matching title | Closure loses no work |
| Repository incompleteness | Cited rows and keyword searches at the named base commit show the items are incomplete; remaining hits are unrelated | Items are not satisfied |
| Base binding | Base commit exists and is an ancestor of the default branch | Content evidence is valid |
| Related pull request | `closingIssuesReferences` is empty and the body states it does not close the issue | No pointer note or code action is necessary |
| Authority boundary | The plan states that the author or a maintainer closes the issue | Reviewer does not close or edit |

### Configuration

```yaml
plan_disposition: close-as-obsolete-tracker
base_binding: named base commit named by the plan
item_state: incomplete, tracked in open owner records
closure_authority: issue author or maintainer
review_verdict: GO when every check holds and coverage is complete
```

### Expected Output

- One evidence row per plan claim, each bound to the named base commit or to live forge state.
- The closeout branch named as obsolete tracker, with the items stated as incomplete.
- The adjudication of each related pull request citation.
- N/A sections, residual risks that the owner epics carry, and a GO or NO-GO verdict with findings.
- One verified review-exchange comment; no label, body, or issue-state change.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| An internal repository | Independent round-1 issue-plan review of an obsolete dated release-checklist tracker, 2026-12-29 | Release, tag, milestone, owner-record, and base-commit checks all held; one related open pull request cited the issue without a closing reference; GO with zero findings. See [notes](issue-review-obsolete-tracker-closeout.notes.md). |

## References

- [automation-loop-exclude-epic-roadmap-issues](automation-loop-exclude-epic-roadmap-issues.md) — a checklist body is a snapshot of child work, not a code spec.
- [plan-disposition-verdict-on-open-issue](plan-disposition-verdict-on-open-issue.md) — the requirements, tracking, and already-delivered verdicts; this entry adds the obsolete-tracker branch.
- [planning-epic-verify-live-child-state](planning-epic-verify-live-child-state.md) — live child and owner state for epic trackers.
- [stale-plan-already-resolved](stale-plan-already-resolved.md) — re-verify captured premises against the current tree.
- [pr-drive-post-merge-closeout-steps](pr-drive-post-merge-closeout-steps.md) — closing-link proof with `closingIssuesReferences`.
- [github-issue-workflow-and-preflight-gates](github-issue-workflow-and-preflight-gates.md) — issue-to-pull-request preflight with closing references.
