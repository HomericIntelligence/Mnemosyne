---
name: code-review-before-merge-workflow
license: BSD-3-Clause
description: "Review completed implementation work for correctness, regressions, maintainability, security, test quality, and cross-stack agreement before merge. Use when: (1) a substantial change or complex fix is complete, (2) a branch is about to merge, (3) the author claims readiness and the claim needs independent technical review"
category: tooling
date: 2026-07-16
version: "1.2.0"
user-invocable: false
tags: [code-review, workflow, evidence, merge-gate, cross-stack, additive-surface, layer-agreement]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/code-review-before-merge-workflow.history"
history-cleanup-date: "2026-09-20"
---

# Code Review Before Merge

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-07-16 |
| **Objective** | Standard workflow for reviewing completed implementation work before merge |
| **Outcome** | Operational — migrated from the Athena `code-review` skill into standard knowledge |

## When to Use

- After a substantial change or complex fix, before merge.
- When an author (human or agent) claims work is ready — review technical evidence, not the author's confidence.
- When review feedback needs an independent recheck after fixes.
- A change adds a value that flows through several layers of one surface, so the tests alone do not prove the layers agree.

## Verified Workflow

### Quick Reference — resolve the review diff against the true base

```bash
# Discover the remote tracked by the current branch (fall back to origin)
branch=$(git branch --show-current)
remote=$(git config --get "branch.${branch}.remote" || echo origin)

# Resolve the remote's default branch unambiguously
default=$(git ls-remote --symref "$remote" HEAD | awk '/^ref:/ {sub("refs/heads/", "", $2); print $2}')

# Fetch that exact base and diff from the merge-base
git fetch "$remote" "$default"
base=$(git merge-base HEAD "${remote}/${default}")
git diff "${base}...HEAD" --stat
git diff "${base}...HEAD"
```

If the base is unclear, inspect branch tracking and the requested review scope. Continue
reviewing independently understood changes; report the diff coverage limit until the base
is resolved.

### Detailed Steps

1. Read the target repository's `AGENTS.md`, the requirements, and relevant plans or issues.
2. Keep the target repository as the current working directory and produce the merge-base diff (quick reference above).
3. Consider an independent reviewer for complex or high-risk changes when delegation is available and authorized. Otherwise review sequentially.
4. Inspect correctness, requirement alignment, security boundaries, error handling, public API compatibility, tests, documentation, and unnecessary complexity. Use the relevant design philosophies to guide judgment about simplicity, boundaries, and observable behavior. Flag tests that pin prose or flaky implementation detail, and artifacts that create ongoing manual synchronization without a demonstrated product consumer.
5. Trace the additive cross-stack surface end-to-end. When a change adds a value that flows through several layers — a migration column and raw table, an ingest normalization, a rollup projection, a dashboard panel, and captured rendered text — check each layer instead of trusting the PR's verification section. Read the code, not only the tests:
   - the migration adds a nullable column and a value check consistent with the additive pattern;
   - the ingest bound is tight (type, allowed states, size) and a malformed record is stored as NULL, not as a loose "declared" record;
   - the rollup projects the latest non-null value, not a mean;
   - the dashboard panel's state and reason columns tell one story — a declared "unsupported" feature must not be reported with a reason that says it is "disabled";
   - captured rendered-text fixtures are re-verified against the render, not trusted from the PR description.

   Concrete example from this session: a review of a telemetry-capability change found that the dashboard mapped a declared unsupported feature to the reason `feature_disabled`, and that the ingest stored a `declared` record with an empty features map. Both layers disagree with the state column, so the report named both findings instead of a clean verdict.
6. Use relevant existing validation evidence and run affected checks when inputs changed or confidence is insufficient. Observe actual repository requirements and report coverage limits honestly.
7. Rank findings as critical, important, or suggestion. Include a path and line, impact, evidence, and concrete remediation for each finding.
8. Verify reviewer claims before changing code. Push back with evidence when a finding is incorrect.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Diff against local main | Reviewing `git diff main...HEAD` without fetching | Stale local base hides or fabricates changes | Prefer a verified merge-base; disclose stale remote evidence when a fetch is unavailable |
| Trusting author confidence | Accepting "it works" from the implementer | Confidence is not evidence | Rank findings from source and applicable observed validation evidence |

## Results & Parameters

### Expected Output

A review report containing:

- Scope and diff reviewed
- The additive path's layer agreement (migration, ingest, rollup, dashboard, documentation, captured fixtures)
- Strengths
- Critical findings
- Important findings
- Suggestions
- Verification commands and results
- Verdict: ready, ready after listed fixes, or not ready

Publish review comments or change GitHub state only within the task’s authorization.
Use existing authorization without asking again for the same action. If publication is
not authorized, deliver the review locally and continue other requested work.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Athena | Shipped as the `code-review` plugin skill; exercised across HomericIntelligence repositories | Migrated 2026-07-16 |
| Private repository | Independent read-only review of an additive cross-stack branch | General pattern only. Do not record internal identifiers. |

## References

- Athena development policy: `docs/policies/development.md` in HomericIntelligence/Athena
- Related: [verification-evidence-audit.md](verification-evidence-audit.md), [finish-branch-delivery-workflow.md](finish-branch-delivery-workflow.md)
