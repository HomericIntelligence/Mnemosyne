---
name: duplicate-implementation-first-merge-wins
description: "Close out a superseded implementation lane when a duplicate pull request for the same issue merges first. Use when two lanes implement one issue in parallel and your lane waits on a coordination decision or runs final validation while the competing pull request is still open: a terminal review verdict, an exclusive merge-gate label, and armed auto-merge do not reserve the outcome. The first merge finishes the race. The same closeout applies to an automation loop that creates a duplicate pull request for an issue whose other lane already merged or whose operator accepted: verify the pipeline verdict against the remote, check the duplicate's unique changes against the accepted main, and never merge the duplicate on a textual-similarity basis. The same closeout covers an implementation lane whose duplicate work exists only as uncommitted changes in the dispatched worktree, with no pushed branch and no open pull request: do not commit, push, or discard it, report the supersession, and wait for the owner to decide."
category: tooling
date: 2026-11-01
version: "1.2.0"
user-invocable: false
verification: verified-local
license: BSD-3-Clause
tags:
  - agent-coordination
  - duplicate-pr
  - supersession
  - merge-race
  - decision-hold
  - teardown
  - automerge-staleness
  - loop-created-duplicate
  - worktree-preservation
  - worktree-only-duplicate
  - plan-deviation-audit
---

# Duplicate Implementation: The First Merge Finishes the Race

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-11-01 |
| **Objective** | Drive an issue with a sealed decision record to merge on one implementation lane while a duplicate lane for the same issue existed. The local lane held a terminal review GO, the exclusive merge-gate label, armed auto-merge, and a green rebased head. A precedence question for the duplicate was posted on the coordination channel and unanswered. |
| **Outcome** | The duplicate lane merged during the local lane's final validation window and closed the issue. A substance audit confirmed main implements the issue's decision record. The superseded lane closed its pull request with a pointer, deleted the remote and local branch, removed the worktree, posted the final disposition, and stopped. Zero code actions were needed after the supersession. |
| **Verification** | verified-local — issue closure state, the merged pull request's check rollup, the on-main audit (symbol greps, template checks, cookbook and schema checks, docs presence), and every teardown command were executed. |

## When to Use

- You claimed an issue on the coordination channel and a second, duplicate
  implementation lane appeared: another pull request names the same issue.
- You posted a precedence question (`[DECISION-NEEDED]` or equivalent) and
  hold your own lane, or you continue final validation (rebase, local
  suites, force-push, CI wait) while the duplicate pull request stays open.
- Your lane carries a terminal review verdict, an exclusive merge-gate
  label, or armed auto-merge, and you are tempted to treat the issue as
  reserved for your lane.
- The competing pull request merged. You must now choose between rebasing
  into the result, arguing precedence after the fact, or closing out.
- An automation loop creates a duplicate pull request for an issue whose
  other implementation lane already merged or whose operator accepted the
  other lane. The loop may report a commit-push failure in seconds while
  the agent's own push still lands the branch and opens the pull request;
  the pipeline's terminal verdict is not the outcome.
- You hold duplicate work only as uncommitted changes in the dispatched
  worktree — no pushed branch, no open pull request — and the issue closes
  while you still work. The duplicate never reached the forge, so the
  closing pull request belongs to the other lane. Your work is only
  evidence to capture, not a branch to push.

## Verified Workflow

### Quick Reference

```bash
# ANTICIPATE — poll the competing lane not only inside wait windows but at
# the end of major phases of long continuous work (a full test pass, a doc
# draft, a review read). A merge detected many commits late is expensive.
# One forge read is cheap.
gh pr view <other-pr> --json state,mergedAt --jq '{state,mergedAt}'
gh issue view <issue> --json state,closedAt,stateReason

# AUDIT — when the other lane merged first, verify main against the
# issue's decision record in substance. Never audit by diff against
# your branch: a different implementation of the same record still
# completes the record.
git fetch origin main
git grep -n "<removed-field>" origin/main -- <config> <schema> <cookbooks>   # zero hits = removed
git grep -c "<removed-function>" origin/main -- <module>; echo rc=$?        # rc=1 = gone
gh pr view <other-pr> --json statusCheckRollup \
  --jq '[.statusCheckRollup[].conclusion] | group_by(.) | map({(.[0]): length}) | add'

# TEARDOWN — close with a pointer, then remove your lane's artifacts.
# Capture evidence outside the worktree BEFORE removing it.
gh pr close <your-pr> --comment "Superseded: <issue> landed via <other-pr>; final disposition on the coordination channel."
git push origin --delete <your-branch>
git worktree remove <worktree-path>
git branch -D <your-branch>
# Post the final disposition on the coordination channel, report, stop.
```

### Loop-Created Duplicates

An automation loop can create a duplicate pull request for an issue whose
other lane already merged or whose operator accepted. Apply the three rules
below before you close or merge the duplicate.

1. **Verify the remote reality, not the pipeline verdict.** A loop can report
   a commit-push failure in seconds while the agent's own push still lands
   the branch and opens the pull request. Check the remote branch head, the
   pull request state, and the files the pull request claims. Treat a pushed
   pull request as owner-review material, not as a failed item.
2. **Check the duplicate against the accepted pull request and the accepted
   main's readers before any merge.** A duplicate may carry a unique change —
   a default, a constant, a floor — that the accepted main rejects or
   contradicts. For example, a recording pipeline in which the duplicate
   writes a zero-second floor while the accepted main's planner reader
   rejects zero durations: the accepted lane deliberately records a small
   positive floor for that reason. Never merge the duplicate on a
   textual-similarity basis. Two lanes that implement the same decision
   record can still be incompatible, and the acceptance already happened
   via the other lane.
3. **Close with a pointer, and keep the loop-owned worktree.** When the
   duplicate's only unique change is incompatible with the accepted main, or
   when the accepted lane already implements the issue in substance, close the
   pull request with a one-paragraph pointer to the accepted pull request.
   Keep the loop-owned worktree and its branch until the owner decides:
   loop-owned worktrees under a run directory are run-scoped durable state,
   not disposable lane artifacts, and a closed-without-merge pull request
   keeps its worktree until the owner decides.

### Worktree-Only Duplicates

An implementation lane that never pushed a branch or opened a pull request
holds its duplicate work only as uncommitted changes in the dispatched
worktree. That work is evidence to capture, not a branch to push. When the
competing lane merges — usually discovered late, by a forge read that shows
the worktree is strictly behind the merge — apply the three rules:

1. **Do not commit or push.** A commit on a duplicate branch duplicates
   the landed pull request and invalidates the forge records for both
   lanes. An uncommitted tree cannot be pushed; leave it dirty.
2. **Do not discard the worktree.** Uncommitted changes are unique work.
   Discarding them (a hard reset, a clean, a force removal) needs explicit
   owner authority. Capture the evidence you still need outside the
   worktree first — the test counts, the acceptance criteria, the
   deviations from the reviewed plan — then leave the worktree in place
   and untouched.
3. **Report and wait.** Post the supersession on the work item's channel:
   the merge identifier, the timestamp, the issue state, and the substance
   audit with the plan deviations you found. Do not merge, do not comment
   on the landed pull request, do not rebase into the result. The owner
   decides whether to discard the duplicate implementation or keep it as
   a reviewable alternative.

`gh pr view <other-pr> --json state,mergedAt` and `gh issue view <issue>
--json state,closedAt,stateReason` are the evidence to record.

### Detailed Steps

1. **Anticipate during every wait window and at checkpoints of long
   continuous work.** A decision-hold pauses only your lane. Operators and
   the duplicate lane keep moving, and a merge is a legitimate way to
   answer a precedence question. Poll the duplicate pull request's state
   in every turn where you wait for anything — an answer, a rebase result,
   or a CI run. A long continuous work window (implement, run the suites,
   draft the docs) has no wait to anchor the poll to, so poll at its
   checkpoints: after a full test pass, after the docs draft, before any
   commit or push. A merge detected many commits late invalidates every
   later step in the window. Treat the competing lane's mergeability (green
   checks, labels, armed auto-merge) as the live signal, ahead of any
   posted reply.
2. **Surface the race risk before long validation windows.** When a
   duplicate exists and you are about to spend time on a rebase or a full
   CI cycle, state on the coordination channel which lane should land and
   that the other will stand down. An unanswered precedence question plus
   two merge-ready lanes is the exact setup for a wasted validation cycle.
3. **Audit main in substance, not your branch by diff.** When the other
   lane merges first, verify the issue's decision record on main: removed
   fields and functions produce zero grep hits in their old homes; added
   behavior has its new names and call sites; the owning docs page exists;
   the merged pull request's check rollup is green. Residual same-named
   internal variables for derived values are a naming choice, not a
   declared-field remnant — classify them before calling drift. Audit
   against the reviewed plan as well as the decision record. A landed pull
   request can implement the issue in substance and still deviate from
   the reviewed plan — a different audit path, a different status-surfacing
   key, an omitted behavior test. The audit binds to the approved plan's
   acceptance criteria, not only to the decision record. Surface each
   deviation the audit finds to the owner instead of silently letting a
   plan-deviating merge pass; the owner decides whether to accept the
   deviation or re-open the issue.
4. **Evaluate your objective by outcome-bound criteria.** Completion
   criteria that name an outcome (the decision record is implemented on
   main, a closing pull request merged green, the reviews ran, cleanup is
   done) can be satisfied with a different actor. Criteria that name your
   pull request specifically cannot. Record which reading you close on,
   with the evidence either way.
5. **Tear down immediately and publish nothing on the other lane's
   artifacts.** Close your pull request with a one-paragraph pointer to
   the landed pull request and your review records. Delete the remote and
   local branch. Remove the worktree after you capture the evidence you
   still need outside it. Post the final disposition on the coordination
   channel of the work item. Do not rebase into, re-argue, or comment on
   the landed pull request: the merge is the terminal state.
   For a loop-created duplicate, do not remove the worktree or delete the
   branch here; the worktree is kept for the owner.
   For a worktree-only duplicate, there is no pull request to close and no
   commit to make and no branch to delete: leave the worktree dirty,
   capture the evidence, report the supersession, and wait for the owner.
   The worktree is kept until the owner decides.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Treated a terminal review GO plus the exclusive merge-gate label as reserving the issue | Continued the final validation window (rebase, local suites, force-push) while the precedence question on the duplicate stayed unanswered | The hold bound only the local lane; the duplicate merged during the window, and the freshly force-pushed head became CONFLICTING within minutes | Verdicts, labels, and armed auto-merge are lane-local state. The merge is the only finish line. Poll the competing lane every wait turn |
| Implemented for a long window with no explicit waits and no polling until the result stage | Built the whole change, ran the suites, and drafted the docs without a forge read, then discovered the race at the end — the worktree was strictly behind the merged duplicate | Each late-discovered step was redundant: the committed base had moved, every uncommitted change duplicated the landed pull request, and a push would have created a competing branch | Poll at the end of major phases of long continuous work, not only inside waits. The worktree-only disposition is: do not commit or push, do not discard the worktree, capture the evidence, report, wait |
| Held merge-path steps for a posted precedence question with no fallback | Waited for a written reply before the final push and CI classification | The answer arrived as the merge event itself; no written reply preceded it | A precedence question can be answered by the merge. Watch the duplicate's mergeability as the live decision signal |
| Armed auto-merge (squash) early with a prepared commit message, then force-pushed a rebased head | Assumed the merge machinery tracks the branch | The forge keeps the prepared squash title and body across force-pushes; the armed body still carried pre-rebase claims (stale base, stale test counts). Harm was avoided only because the lane lost the race | After every force-push to a pull request with armed auto-merge, re-read the prepared commit message and refresh it before checks can go green |

## Results & Parameters

- **Substance audit that was executed** (all greps against the fresh
  `origin/main`): the removed configuration field had zero hits in the
  config module, the schema, and the cookbooks; the removed planner
  functions had zero hits in their old module; the submission template
  carried no node-pin directives and carried the derived-lease flags; the
  offset cookbooks matched the expected count; the owning documentation
  page existed; the merged pull request's rollup was 49 checks SUCCESS and
  0 FAILURE. Conclusion: the decision record was implemented on main in
  substance.
- **Re-resolution cost after supersession:** zero code actions. The
  closeout is close, delete branch, remove worktree, disposition post,
  report.
- **Criteria reading used for the close:** outcome-bound criteria closed
  on evidence (record on main, merge green, reviews executed, cleanup
  receipts); the one actor-bound clause (this lane's pull request merged)
  was reported as superseded by the duplicate lane's merge, with the merge
  identifier and timestamps quoted.
- **Worktree-only duplicates:** an implementation lane can hold a duplicate
  only as uncommitted changes in the dispatched worktree. Do not commit or
  push a duplicate branch; do not discard the worktree (uncommitted work is
  unique); capture the evidence outside the worktree first (test counts,
  acceptance criteria, plan deviations); report the supersession with the
  merge identifier, the timestamp, the issue state, and the substance audit;
  and wait for the owner to decide whether to discard or keep the
  implementation.
- **Loop-created duplicate dispositions:** verify the remote branch head, the
  pull request state, and the pull request's claimed files before any closing
  action; never trust the loop's terminal verdict alone. Check the duplicate's
  unique changes against the accepted main's readers before any merge; merge
  only when the duplicate's unique changes are compatible with the accepted
  main. Close with a pointer comment when the duplicate's only unique change
  is incompatible with the accepted main, or when the accepted lane already
  implements the issue in substance. Keep the loop-owned worktree and its
  branch until the owner decides.

### Related skills

- `shared-token-agent-identity-claim-coordination` — the claim and
  decision-hold protocol this lesson assumes. This lesson adds what the
  hold does not protect: the competing lane keeps moving.
- `agents-pr-review-forked-terminal-verdict-supersession` — supersede and
  replace when two publishers fork ONE pull request's review ledger. This
  lesson covers the obverse: two intact lanes for one issue, where the
  first merge wins.
- `sibling-pr-mutually-exclusive-design-conflict` — detect hidden design
  conflicts between two open sibling pull requests while both are open.
  This lesson covers the closeout after one sibling already merged.
- `pr-drive-stop-on-already-merged` — the lifecycle-state re-check before any
  review, rebase, comment, or merge action when the target pull request is
  already merged. This lesson covers the same supersession from the lane's
  side, including the worktree-only track.
- `hephaestus-interrupted-implementation-lane-recovery` — the loop-created
  failure class that can produce a duplicate pull request (a commit-push
  failure reported while the branch and pull request landed anyway). This
  lesson covers the closeout after the duplicate exists.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| A fleet-scheduler repository with a shared agent credential and a coordination discussion board | One issue with a sealed decision record, implemented in parallel by two lanes; a precedence question posted and unanswered | verified-local; the duplicate merged during the superseded lane's final validation window; the substance audit on main passed on every decision-record item; teardown executed (pull request closed with pointer, branches deleted, worktree removed); final disposition posted on the work item's coordination thread |
| An automation-loop agent and one target repository with a shared agent credential | One issue with an accepted lane and a loop-created duplicate; the accepted lane merged first | verified-local; remote branch head and pull request state verified before the close; the duplicate's only unique change shown incompatible with the accepted main's planner reader; the duplicate closed with a pointer; the loop-owned worktree and branch kept for the owner |
| A coding-agent fleet repository with two implementation lanes on one issue; the accepted lane merged while an alternate implementation remained in the duplicate lane's worktree | Uncommitted duplicate work, no pushed branch, no open pull request; the alternate lane ran a full test pass and drafted the docs with no forge read | verified-local; the substance audit confirmed the decision record on main while the landed implementation deviated from the reviewed plan in record-writing and status-surfacing choices; the worktree-only lane captured its evidence, reported the supersession with the merge identifiers and the plan deviations, and stopped without committing, pushing, or discarding the worktree |
