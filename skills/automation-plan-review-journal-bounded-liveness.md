---
name: automation-plan-review-journal-bounded-liveness
license: BSD-3-Clause
description: "Keep issue-based plan/review loops compact and live. Use when: (1) an issue has canonical plan and review comments, (2) review amendments risk growing the timeline, (3) repeated plans must stop without oscillation, (4) migration must remove old actor-owned raw reviews and diffs safely, (5) plan admission or review routing fails closed with 'plan marker identity conflict: ambiguous actor-owned comment aliases' on an issue that carries legacy comment history, or (6) a plan above the canonical-plan context limit triggers a lossless decomposition that cannot produce an executable work unit for documentation-only work, (7) you are about to edit a canonical plan while a review panel is already running and ask how to do it safely."
category: architecture
date: 2026-07-21
version: "2.3.0"
user-invocable: false
verification: verified
tags:
  - automation-loop
  - plan-review
  - canonical-comments
  - bounded-context
  - no-progress
  - liveness
  - state-machine
  - prompt-budget
  - marker-identity
  - mid-flight-edit
---

# Automation Plan-Review Journal: Canonical Comments and Liveness

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-08-08 |
| **Objective** | Keep the linked issue limited to the latest plan and latest plan review while preserving restart safety and terminating repeated no-progress amendments. |
| **Outcome** | ProjectHephaestus replaced append-only public history with two actor-owned canonical comments, bounded hidden plan fingerprints, patch rejection, PR-scoped reply recovery, and a dry-run-first migration for legacy comments. |
| **Verification** | Verified by the ProjectHephaestus #2719 implementation: 7,017 unit tests passed, the focused journal/prompt/migration suites passed, and a live dry-run against issue #2363 identified the expected canonical update and three obsolete actor-owned comments with zero failures. |

## When to Use

- A workflow writes plans and reviews to a GitHub issue.
- Repeated review rounds are making the issue or prompt context grow.
- Only the current plan and current critique are actionable.
- An amendment can repeat the immediately prior plan or oscillate back to an older one.
- Legacy issues contain archived full plans, raw plan diffs, old reviews, skip-reason comments, or reply-recovery records.
- A run log shows `FAIL:plan admission failed: plan marker identity conflict: ambiguous actor-owned comment aliases for '<marker>'; manual recovery is required` on an issue whose timeline carries several historical comments with the same marker.
- A review run ends with `BLOCKED:plan_decomposition_generation_exhausted` on a plan above the canonical-plan context limit, especially when the work is documentation-only.
- You are about to change the canonical plan or the canonical review while a review panel is already in flight.

## Verified Workflow

### Quick Reference

```text
Linked GitHub issue:
  original issue body and human comments
  latest actor-owned canonical plan
  latest actor-owned canonical plan review

On amendment:
  normalize candidate content
  reject raw patches before publication
  compare against current + bounded prior fingerprints
  if unchanged or repeated: transition to the durable blocked path
  otherwise: replace the two canonical comments in place

Detailed implementation evidence:
  commits and PR-native review threads

Legacy cleanup:
  dry-run all open and closed issues
  mutate only comments GitHub proves belong to the authenticated actor
  fail one malformed issue without deleting its content
```

### Detailed Steps

1. Treat the issue body as the immutable task and mutually exclusive labels as the durable state authority. Comments are current audit/context pointers, not authorization.

2. Keep exactly two automation-owned comments on the linked issue: the latest complete implementation plan and the latest complete plan review. Update those comments in place on every review cycle. Do not append superseded raw plans or reviews.

3. Put a concise cumulative `Changes from Review` section in the current plan. Preserve useful prior bullets and fold new findings into high-level themes. Do not quote raw reviewer output, enumerate line-by-line findings, or include code patches.

4. Reject unified patches before publication. Detect fenced `diff` blocks, `diff --git` headers, and unified hunk headers. A plan describes intended behavior and verification; Git commits remain the source of patch history.

5. Preserve liveness with bounded fingerprints rather than full historical bodies. Normalize away generated markers and revision metadata, hash the plan, keep a fixed number of prior hashes in hidden canonical metadata, and block an identical or previously seen candidate before another revision/job is created.

6. Keep auxiliary artifacts off the linked issue. Log skip reasons while the `state:skip` label remains authoritative. Store transient implementation-reply recovery on the PR and leave human-facing replies attached to native review threads.

7. Migrate old timelines with a dry-run-first, ownership-checked command. Scan open and closed issues but exclude PRs; preserve the issue body and every human/foreign comment; upsert canonical bodies; delete only strictly recognized actor-owned legacy artifacts; re-read after apply and require convergence. A malformed marker or conflicting legacy identity fails only that issue before deletion.

The same ambiguous-identity guard also runs at plan admission and review routing, outside any migration. When an issue timeline holds two or more actor-owned comments with the same marker, the loop cannot select one canonical comment, so it fails closed and stops the lane: `plan admission failed: plan marker identity conflict: ambiguous actor-owned comment aliases for '<marker>'; manual recovery is required`. There is no automated recovery by design. The operator recovery is:

1. Enumerate the marker-bearing comments on the issue with their authors and timestamps.
2. Keep the comment that is the current canonical artifact under the ownership and exact-format rule above; the newest verified one is the usual keep candidate.
3. Remove or supersede each stale alias so exactly one actor-owned marker comment remains. Deleting on the marker prefix alone is destructive (the failed-attempts table below).
4. Rerun the loop; admission then resolves the single canonical comment and advances.
5. If authorship does not disambiguate (for example several automation actors write under one shared token), compare each candidate's format and content against the exact recognized canonical format before any deletion, and keep a record of the decision in the issue thread.

8. Test observable behavior: canonical comment count remains two across amendments, raw patches never publish, repeated plans block, foreign marker comments remain inert, dry-run performs no writes, apply is idempotent, and restart repairs a stale canonical review without appending history.

9. Treat the canonical-plan context limit as a hard input to the planner. When a plan exceeds the limit and the stage reports a lossless-size decomposition, shrink the plan below the limit instead of relying on decomposition for non-code work. The decomposition grammar accepts only focused test, lint, type, pre-commit, or named selector commands; a documentation-only plan has none of these. Do not add a selector recipe or a fake lint target only to pass the grammar. See "Plan-size decomposition dead end" below.

## Plan-size decomposition dead end

A plan-review stage can treat an oversized canonical plan as a request for lossless decomposition when at least one NOGO exists. The decomposition path is built for code changes: each work unit must name repository paths and at least one verification command from a closed grammar (`uv run pytest`, `uv run ruff check`, `uv run ruff format --check`, `uv run mypy`, `uv run pre-commit run`, or a named `just` recipe). A documentation-only plan has no such command. If the plan is over the observed 12,000-character limit, the path can exhaust its generation budget and end in `BLOCKED:plan_decomposition_generation_exhausted`.

Recovery:

1. Read the current canonical plan and confirm its payload length is over the limit.
2. Rewrite the plan below the limit. Keep every requirement and every review fix. Remove duplicated evidence, verbose templates, and sections that do not change a decision.
3. Do not add a `just` recipe, a Markdown lint target, or a test file only to satisfy the grammar. That changes the repository to satisfy a tool, not the task.
4. Re-run planning and plan review. The planning stage fast-forwards when a canonical plan exists; the review then sees the smaller plan.
5. Keep the plan small on later amendments. A review amendment can expand the plan past the limit again; state the size limit in the plan's review-response section.

## Sealed Editing Window: Never Re-Post Mid-Flight

Treat every review panel as a sealed window on the canonical artifacts. A review panel snapshots the canonical plan when it opens and judges the plan from that snapshot. Editing either canonical comment while the panel runs does not update the round; it does the opposite:

- the pipeline detects a canonical plan that changed mid-flight and rejects the round
  (`canonical plan changed during the review panel; rejecting the round`);
- the lane then retracts the approved state (`forced revision entry; add ['state:plan-no-go']`)
  and re-runs the full path: advise job, planner job, publication, a fresh review panel, and a new
  budget.

Rules:

- Do not edit, re-post, or rewrite the canonical plan (or the canonical review) while a review
  panel is in flight. The fastest safe edit is no edit: do the planning work and let the pipeline
  own plan revisions.
- If the canonical plan must change, do it between rounds — when no panel is running — and let
  the pipeline own the revision path. A side edit from outside the loop is not a supported way
  to change the artifact the pipeline is judging.
- A correction is not held hostage by a live panel. Stage the evidence, and only change the
  canonical artifact after the round closes; if a round is running, say so and stop.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Retain every plan/review/diff on the GitHub issue | Appended complete old plans, unified diffs, reviews, skip explanations, and recovery records as new comments. | Issue timelines and API/model context grew without bound; stale critique competed with the current decision and source patches duplicated Git history. | Keep only the latest canonical plan and review. Put detailed evidence in commits and PR-native review threads. |
| Bound prompts but preserve complete public history | Excluded older comments from agent prompts while leaving them on the issue. | This reduced prompt projection but did not solve noisy, oversized GitHub issues or costly comment ingestion. | Compact the durable public surface itself; bounded prompt projection alone is insufficient. |
| Delete every marker-bearing comment | Considered marker prefixes sufficient proof of automation ownership. | A human or another actor can quote the same marker, making prefix-only deletion destructive. | Require GitHub-authenticated ownership plus an exact recognized format before mutation. |
| Treat only reviewer-emitted `BLOCKED` as no progress | NOGO amendments continued until the fixed iteration budget even when the planner returned the same plan. | The loop re-reviewed identical work and could oscillate between old plans. | Compare normalized current and bounded prior fingerprints before publication and enter the durable blocked path immediately. |
| Compare raw stored comment bodies | Compared generated comment text directly. | Revision markers and wrappers made equivalent plans look different. | Normalize to plan payload before hashing or equality checks. |
| Use lossless decomposition for a documentation-only plan | A NOGO review on a plan above the canonical-plan context limit triggered decomposition. The generated work units used a selector recipe that did not exist and a formatter check on a Markdown file. | The grammar admitted the commands syntactically, but the work units were not executable. Three generation rounds were rejected, and the lane ended `BLOCKED:plan_decomposition_generation_exhausted`. | Keep a documentation-only plan below the limit and use its real documentation checks outside the decomposition grammar. Do not add a selector or a fake lint target. |
| Re-post the canonical plan comment while the review panel was in flight | Rewrote the canonical plan so the reviewer could see the final text before the panel finished. | The pipeline detected the canonical plan changed mid-flight and rejected the round; the lane forced a full revision cycle and re-spent the planner, advising, and fresh review budget. | Edit the canonical artifacts only between rounds. Let the pipeline own plan revisions; a side edit invalidates the round. |

## Results & Parameters

| Item | Required contract |
|------|-------------------|
| Linked issue automation comments | At most one actor-owned canonical plan and one actor-owned canonical plan review. |
| Review-cycle summary | Cumulative high-level bullets in the latest plan only. |
| Patch content | Reject fenced diffs, `diff --git`, and unified hunk headers before publication. |
| Historical liveness state | Fixed-size prior normalized-plan fingerprints, not full bodies. |
| No-progress result | Durable blocked state; no new revision and no further planner/reviewer job. |
| Skip explanations | Structured run log; `state:skip` remains durable authority. |
| Implementation discussion | Commits and PR-native review threads. |
| Migration default | Dry-run, open + closed issues, PRs excluded. |
| Mutation authority | Exact recognized format plus authenticated actor ownership. |
| Apply verification | Re-read every changed issue and require idempotent two-comment convergence. |
| Ambiguous marker identity | Fail closed at admission, review routing, and migration; manual disambiguation per the step-7 recovery; never delete on the marker prefix alone. |
| Plan-size trigger | A NOGO plus a canonical plan over the resolved context limit can start lossless decomposition. Keep the plan under the limit when the work has no test, lint, type, or selector command. |
| Decomposition verification grammar | Only focused `uv run pytest`, `uv run ruff check`, `uv run ruff format --check`, `uv run mypy`, `uv run pre-commit run`, or a named `just` recipe. A command can pass the grammar and still be non-executable for the work. |
| Mid-flight edit rule | The canonical artifacts may not be edited while a review panel is in flight. Editing invalidates the round and forces a new revision cycle. Edit between rounds and let the pipeline own the revision. |

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| ProjectHephaestus | Issue #2719 implementation | Canonical replacement, bounded fingerprints, patch guard, PR-scoped handoff journal, strict migration planner/CLI, docs/ADR, and full unit suite (7,017 passed). |
| ProjectHephaestus | Live dry-run on issue #2363 | Proposed one canonical metadata update and deletion of three obsolete actor-owned artifacts; zero failures and no writes. |
| ProjectHephaestus | 50-issue wave, live admission failure on a legacy comment-heavy issue (2026-10-28) | [notes.md](automation-plan-review-journal-bounded-liveness.notes.md) |
| Automation planning run | Documentation-only enablement plan, 12,479 characters, one NOGO (2026-11-23) | Lossless decomposition was requested; three drafts were rejected; the lane ended `BLOCKED:plan_decomposition_generation_exhausted`. A 9,287-character rewrite removed the size trigger. [notes.md](automation-plan-review-journal-bounded-liveness.notes.md) |
| Automation pipeline run (2026-12-30) | A session re-posted the canonical plan comment while the review panel was in flight. | The pipeline logged `canonical plan changed during the review panel; rejecting the round` and forced a revision entry. The lane re-ran the full path (advise job, planner, fresh panel). [notes.md](automation-plan-review-journal-bounded-liveness.notes.md) |
