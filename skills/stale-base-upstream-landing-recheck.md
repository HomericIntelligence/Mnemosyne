---
name: stale-base-upstream-landing-recheck
description: "Re-verify upstream before implementation, before push, and at a resume after a long pause. Use when a fix lane starts from aged CI-failure evidence, several agents repair the same failure set, or a paused lane resumes and the issue, default branch, or pull-request state may have changed: upstream can land the same scope during the work or the pause, and the local diff or branch becomes a duplicate. Fetch, audit upstream coverage, and stand down on coverage."
category: tooling
date: 2026-12-30
version: "1.1.0"
user-invocable: false
tags: [upstream-landing, stale-evidence, dedupe, trunk-freshness, multi-agent, stand-down, resume, closed-issue, issue-state, landed-artifact]
---

# Stale Base Upstream Landing Recheck

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Prevent duplicate implementation when upstream lands the same scope during a long-running lane or during a long pause before the lane resumes. |
| **Outcome** | Operational: the lane completes its own work only when upstream coverage is absent, and stands down early when coverage exists. At a resume after a pause, a closed issue with a landed artifact ends the lane without a push. |

## When to Use

Use this skill when:

- a fix or feature lane starts from CI-run evidence or an issue comment that
  is hours old, and the trunk receives other merges on the same day;
- several agents or lanes repair the same failure set or issue in parallel;
- the worktree or branch base stayed unchanged since the lane started, and
  the implementation lasted longer than the typical merge interval of the
  repository;
- a long-paused implementation lane resumes after an outage or interruption,
  and the issue, the default branch, or the pull-request state may have
  changed in the gap;
- a local-only branch with several commits sits far behind the default
  branch, and the issue is closed with the implementation already present on
  the default branch;
- a bisect identified the breaking commit, the repair is ready, and the next
  step is to push a branch and open a pull request.

## Verified Workflow

### Quick Reference

Before implementation starts, and again before any push:

```bash
git fetch origin main
git log --oneline <lane-base-sha>..origin/main -- <files the lane touches>
```

For each listed commit, read the commit message and, when the message names
the same scope, read the diff. Coverage in upstream ends the lane: archive
the local diff, record the stand-down, and stop.

At a resume after a long pause, check the issue record and the landed
artifacts first. This costs seconds and is decisive when the base is far
behind:

```bash
git fetch origin
gh issue view <issue> --json state,closedAt,closedByPullRequestsReferences
git ls-tree origin/<default> -- <landed-path>
git ls-remote origin refs/heads/<branch>      # empty output: the branch was never pushed
gh pr list --head <branch> --state all --json number,state
git rev-list --count <lane-base>..origin/<default>
```

Decision:

- The issue is `CLOSED` by a merged closing pull request, the landed artifact
  is on `origin/<default>`, and the lane has no remote branch or pull
  request: upstream discharged the scope. Stop the lane. Do not push the
  local branch, do not open a duplicate pull request, and do not re-apply the
  work on the old base. Report the external-state blocker with this evidence.
- A successor issue extends or changes the scope: read its state too. If it
  is closed with a merged pull request, the residual scope is zero. If it is
  open, scope the work from that issue on a new base, not from the stale
  branch.
- The issue is `CLOSED` but no landed artifact exists on `origin/<default>`:
  do not push from the stale branch. Treat the close as disputed, and check
  the issue disposition before you implement.
- The issue is open and upstream coverage exists: apply the normal stand-down
  rule.

Do not delete an unpushed local branch or worktree on your own authority at
a stand-down. Preserve the local work until the owner authorizes a discard.
Do not re-run the complete local test suite before the resume check: a green
run does not change a closed issue or a landed artifact.

### Suggested Approach

1. Record the lane base: the exact trunk commit and CI run the evidence
   comes from, at claim time. This base is the comparison anchor for every
   later freshness check.
2. Claim-time dedupe comes first (search open and closed issues and pull
   requests by signature). This skill covers the interval that dedupe cannot
   see: landings that happen after the claim, during the work.
3. At implementation start, fetch and list upstream commits that touch the
   lane's files since the base. A non-empty list means the evidence snapshot
   is aged: audit each commit before writing code.
4. Before push, repeat the same check. Gate the branch push and the pull
   request on its result, not only on local test status.
5. On upstream coverage, compare semantics, not only commit titles. An
   upstream commit that repairs the same tests with a different technique
   still ends the lane unless its change leaves an independently useful gap.
6. On stand-down, keep the discarded diff as an archive, post the reason in
   the coordination channel, and remove the worktree when the owner
   authorizes a discard. Do not force a duplicate pull request just to
   preserve the work.
7. At a resume after a pause, run the resume check before any other work:
   verify the live issue state, the closing pull request, the landed artifact
   on the fetched default branch, the remote branch, and the base lag. A
   closed issue with a landed artifact ends the lane even when the local
   branch has several commits and partial uncommitted work.
8. Report the stand-down result with the concrete evidence: issue state and
   closing pull request, the landed path, the remote-branch state, and the
   commit lag. Name the external state as the blocker.

Do not relax the check because the lane is nearly done. A completed local
fix does not reduce the cost of a duplicate merge; it increases it.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Implemented a full multi-group fix from CI-run evidence one day old, and checked upstream activity only after the local tests were green. | Four upstream pull requests had landed the same failure groups during the lane; the local diff (thousands of lines) was functionally duplicate and was discarded at push time. | Fetch-and-audit belongs at implementation start and again at push, not at push alone. The green local run did not change the duplication. |
| Attempt 2 | Treated claim-time issue and pull request search as sufficient freshness control for a long lane. | The search was correct at claim time; landings during the following day were invisible to it. | Claim-time dedupe and mid-work freshness are separate checks. Both are necessary; neither replaces the other. |
| Attempt 3 | Resumed a multi-phase local implementation after a long pause and continued local verification without re-reading the issue record. | During the pause, another pull-request series closed the issue and landed the implementation and its guard checks on the default branch; a successor issue that extended the scope was also closed. The local branch was more than a thousand commits behind, had no remote branch, and duplicated landed work. | At a resume, read the issue record and the landed default-branch artifacts before you continue or push. Stop and report the external-state blocker. |

## Results & Parameters

### Configuration

| Parameter | Value | Meaning |
| --------- | ----- | ------- |
| lane base | exact trunk SHA and CI run id recorded at claim time | anchor for every freshness comparison |
| audit scope | every file the lane modifies or plans to modify | upstream commits outside this set cannot duplicate the lane |
| check points | implementation start and before push | the two moments where duplicate work is still avoidable |
| coverage rule | semantic overlap with the lane scope ends the lane | applies even when the upstream technique differs |
| resume check | issue state, closing pull request, landed artifact, remote branch, base lag | first check after a long pause; a landed artifact on a closed issue ends the lane |
| stand-down authority | preserve unpushed work unless the owner authorizes a discard | a resume can show the work is obsolete, but worktree removal is an owner decision |

### Verification

- The `git log` command at each check point names every upstream commit in
  the audit scope since the lane base, so coverage is evidence, not
  assumption.
- A lane that passes both checks opens its pull request against a current
  upstream picture; a lane that finds coverage stands down with the
  superseding commits named in its records.
- At a resume, a closed issue with a landed artifact on the fetched default
  branch names the external-state blocker. No push and no duplicate pull
  request occurs.

## Provenance

A multi-group test-failure repair ran for about a day from CI-run evidence.
Four upstream pull requests landed the same scope during the lane. The full
local diff was discarded at push time after a late `git fetch` exposed the
landings. The two checks above would have ended the lane about a day
earlier, and the stand-down record preserves the superseding commit set as
evidence.

In a second case, a multi-phase local implementation was paused for several
weeks after an infrastructure outage. During the pause, another pull-request
series closed the issue and landed the implementation and its guard checks on
the default branch; a successor issue that extended the scope also closed.
The resumed lane was more than a thousand commits behind the default branch,
had no remote branch, and held two local commits plus partial uncommitted
work. The resume check ended the lane before any push and reported the
external-state blocker. Supporting detail is in
[the notes](./stale-base-upstream-landing-recheck.notes.md).
