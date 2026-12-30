---
name: plan-review-strict-rubric-iteration
license: BSD-3-Clause
description: "Improve implementation plans with relevant engineering principles and actionable review findings. Use for design tradeoffs, incomplete handoffs, revisions that need another review, plan revisions whose amendment block or binding block carries a stale or superseded requirements identity, and plans whose file, symbol, or line locators must be proved against the tree before a verdict, and re-reviews (R1+) where the prior review asserted tree claims or the plan claims a fix that depends on the current code."
category: architecture
date: 2026-06-11
version: "1.5.0"
user-invocable: false
verification: verified-local
tags: [plan-review, architecture, github-issues, design-docs, rubric, requirements-identity, amendment-rebinding, stale-binding, dependency-set-drift, issue-deduplication, locator-verification, citation-verification, claim-verification, false-completion]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/plan-review-strict-rubric-iteration.history"
history-cleanup-date: "2026-09-20"
---

# Iterative Plan Review with Strict Rubric

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-06-11 |
| **Objective** | Improve implementation plans through relevant design principles, actionable findings, and review proportionate to unresolved risks |
| **Outcome** | Successfully reviewed 6 interrelated issues across 4 rounds — 3 plans approved at round 2, 3 needed revision and were approved at round 3 |
| **Verification** | verified-local |
| **Date** | 2026-11-04 |
| **Objective** | Add the amendment-rebinding check: decide whether a plan revision still binds the current issue requirements, and keep the issue body as the requirements authority. |
| **Version** | 1.3.0, minor bump: a plan revision can rebind its requirements without reaching the decisions it dropped or added (carries the 1.2.0 rubric and artifact boundaries). |
| **Verification** | verified-local: one plan-review round applied the check and found a plan written for a superseded scope. |
| **Date** | 2026-11-07 |
| **Objective** | Add the locator check: prove each cited file, symbol, and line range against the tree before any grade. |
| **Version** | 1.4.0, minor bump: a specific plan can cite locations that are absent or moved, so phase 2 proves each locator before grading (carries the 1.3.0 rebinding check). |
| **Verification** | verified-local: one round-0 review read every cited path and line range before grading, and it corrected an initial statement of an unproven count. |
| **Date** | 2026-12-30 |
| **Objective** | Add the R1+ prior-claims check: prove the prior review's tree claims and the plan's fix premises against the tree in a re-review, instead of crediting either artifact on its text. |
| **Version** | 1.5.0, minor bump: a re-review grades two iterations of an artifact chain (prior review and revised plan), and both carry unverified tree claims. |
| **Verification** | verified-local: one iteration-1 plan re-review re-read the prior review's source claims, each line anchor, and the premise the plan's fix relied on; the prior review had one false fixture-missing claim, and the plan's fixes matched the code. |

## When to Use

- Reviewing implementation plans for GitHub issues before coding begins
- An epic has multiple interrelated child issues that need coordinated plan approval
- A plan has material risks or missing decisions that review could clarify
- You want to apply software engineering principles as concrete review criteria
- You need iterative refinement: write plan → review → fix findings → re-review
- You review a plan revision, and the plan carries an amendment block, a binding block with a requirements identity, or a changed validation policy
- A plan names a dependency set, a scope list, or a requirement map, and the issue body changed since the previous revision
- The plan cites files, symbols, or line ranges, or it claims that the current code already satisfies a requirement
- You review a plan revision in R1 or later, and the prior review asserted tree facts (a file present or absent, a helper behavior) or the plan claims to fix a blocking finding by a mechanism the current code supports or could contradict

## Verified Workflow

> **Warning:** This workflow has been validated locally. Treat as a hypothesis until CI confirms.

### Quick Reference

```bash
# Fetch issue body
gh issue view {issue_number} --repo {owner}/{repo} --json title,body

# Post review as comment
gh issue comment {issue_number} --repo {owner}/{repo} --body-file /tmp/review{issue}.md

# Post revised plan as comment
gh issue comment {issue_number} --repo {owner}/{repo} --body-file /tmp/plan{issue}v{n}.md

# Prove cited locators in parallel (one read per family of evidence)
rg -n '<cited symbol or text>' <cited path>
sed -n '<start>,<end>p' <cited path>
ls <cited path with a glob for uncertain names>
```

### Detailed Steps

#### Phase 1: Prepare the Rubric

1. Select the relevant principle-based questions; use them to guide judgment:
   - **P1 KISS**: Is the solution as simple as possible?
   - **P2 YAGNI**: Is everything in the plan required by the issue?
   - **P3 TDD**: Are tests named and defined before implementation?
   - **P4 DRY**: Is there code reuse from existing codebase?
   - **P5 SOLID/SRP/OCP/DIP**: Single responsibility, open-closed, dependency inversion
   - **P6 Modularity**: Clean module boundaries and interfaces
   - **P7 POLA**: Intuitive behavior, no surprising side effects

2. Define stage-specific dimensions:
   - Requirements alignment: every AC mapped to concrete steps
   - Plan completeness: setup, implementation, test, rollback steps named
   - Concreteness: real file paths, function signatures, module paths
   - Risk surface: no destructive ops, no scope creep
   - Verification plan: copy-paste-run commands
   - Stage handoff: implementer has everything needed

3. Assess the evidence and tradeoffs directly. Avoid default-failure grading or a score threshold unless an external consumer requires it.

#### Phase 1a: Rebind Amendment Revisions to the Issue Body

Run this phase when the artifact declares an amendment, a requirements identity, or a changed validation policy. The issue body is the requirements authority. A plan-written requirement map is not.

1. Compare every requirements identity in the artifact. If the plan states two different values, or if any section says its own binding describes a previous epoch, the binding check fails. Report one no-go that names the conflict; do not select a graded verdict for the whole artifact.
2. Compare the artifact against the issue body alone:
   - **Dependency set:** list the issue Dependencies and the artifact Required dependencies. A dropped dependency or an undeclared one that gates the design is a requirements-alignment finding.
   - **Requirement map:** remove each requirement-map row that the issue body does not state. A row that changes the subject of the issue is a P2/YAGNI finding.
   - **Scope list:** confirm that every Scope bullet has a plan step and a named artifact. A narrowed bullet, such as an operator-procedure list that loses items, is a silent scope reduction.
   - **Deduplication section:** confirm that no plan step re-owns work that the issue transfers to another issue. A re-owned transfer is a requirements-alignment and Non-goal conflict.
   - **Acceptance criteria:** name the test or command that proves each criterion. A criterion with no named check is a verification finding.
3. Compare the plan revision with the previous revision. List each decision that the new revision changes, adds, or drops, and check that the new revision addresses each one. A policy change does not discharge a scope finding.
4. Do not rebuild an asserted integrity hash. If a recomputation does not match, report the limit and base the finding on the text of the artifact.

#### Phase 2: Prove Cited Locators Before Grading

A plan is often specific because it cites paths, symbols, and line ranges. A citation that
is absent, moved, or says the opposite makes the plan look complete while it is not. Grade
only after you prove each locator.

1. **Classify each citation.** Read the cited range. Confirm that it exists and that it
   supports the claim that the plan makes about it. Read the target range, not the whole
   file. Do not accept a path, line number, or quoted text as proof by itself.
2. **Resolve uncertain names with a search.** If an exact path is missing, search sibling
   directories with an extension glob before you report a missing artifact. A similar name
   in another directory can prove that the plan cited the wrong lane. A search that finds
   the content elsewhere shows a location defect, not a missing artifact.
3. **Prove "already exists" claims.** When the plan says that the current code already
   meets a requirement, find the implementing code and its consumer. Read the caller to
   confirm the behavior that the plan depends on.
4. **Prove the line claim and the range claim separately.** A line number can be correct
   while the cited range describes a different section. Report a range defect as a
   concreteness finding.
5. **Record each cited location as one result.** Use one of these results: present,
   present at a different location, absent, or contradicts the plan. Bind each result to
   the revision that you read. Do not claim a citation is stale when the review base moved.
6. **Grade unproven claims as defects.** A citation that you cannot prove is a concreteness
   finding, not a pass. If a key locator is absent or contradicted, the plan cannot get GO,
   regardless of its other grades.
7. **Keep the review bounded.** Read the cited ranges, a small glob or search result, and
   the consumer when the claim needs it. Do not audit the repository.

#### Phase 2b: Verify Prior Iteration's Claims and Fix Premises (R1+)

A re-review grades two artifacts from earlier rounds: the prior review and the revised
plan. Both carry unverified tree claims, and the "Changes from Review" section in the plan
is a summary, not evidence.

1. **Prove each prior review tree claim against the tree.** For every claim the prior review makes about the current tree (a file, fixture, or symbol present or absent, a line range, a helper's behavior), run the deterministic check: `ls`, `rg`, `sed`, `gh`, or the named command. Accept the finding, refute it, or reject it as unverifiable — record the check and the result. A prior review can assert a false tree claim, and the revised plan's fix can be built on the false version of it; drop neither on the review's word.
2. **Re-confirm the premise each fix relies on.** For every blocking finding the prior review raised that the revised plan claims to address, re-read the mechanism the fix depends on in the current code (the named loader, helper, call site, or extractor). Confirm that the current behavior matches the premise (e.g., that the loader really collapses the states the fix depends on). A fix credited on text alone is a declined proof of both artifacts.
3. **Grade unproven claims as findings.** A prior review claim or a fix premise that cannot be checked, or that contradicts the tree, is a concreteness finding for the re-review, not a pass. If a key premise is absent or contradicted, the revision cannot get GO, regardless of its other grades.
4. **Record each disposition and keep the check bounded.** Say which prior review claims were verified, refuted, or could not be checked, and bind each result to the revision you read. Read the cited ranges and run one short check per claim. Do not re-audit the repository.

#### Phase 2a: First Review Round

1. Fetch all issue bodies and titles via `gh issue view`
2. When independent review is useful and available, provide the reviewer with:
   - The issue requirements (acceptance criteria)
   - The proposed plan
   - The strict rubric dimensions
   - The revision that the locator check must use
   - A request for actionable findings, reasons, and verification limits
3. Use a GO/NOGO format only if the consuming workflow requires it.
4. Publish review comments when authorized; otherwise keep the review local.

#### Phase 3: Revision Loop

1. For each issue with material findings:
   - Extract specific, actionable findings from the review
   - Revise the plan to address those findings, locally or through available delegation
   - Bump the plan version (v1 → v2 → v3...)
   - Update the canonical plan when publication is authorized
2. Re-review ONLY the revised plans (not the GO plans)
3. Re-review when revisions or unresolved material findings justify it. Continue authorized implementation once its decisions are sufficiently clear; avoid rounds that add no useful evidence.
4. Run the Phase 2 locator check again on a revised plan. A revision can add new locators or move existing ones.

#### Phase 4: Final Compilation

1. Compile comprehensive task descriptions for each issue:
   - Full final plan with code snippets
   - Review history summary (how findings were resolved per round)
2. Deliver the complete handoff through the authorized channel and continue implementation if it is part of the task.

### Plan Artifact Boundaries

Aim for a plan with enough detail to implement and a structure that is easy to review.
Maintain one canonical, standalone plan artifact and make all review rounds refer to
that artifact rather than reproducing it.

1. **Prefer precise prose to illustrative code.** Include a fenced snippet only
   when prose cannot unambiguously express a public contract, a non-obvious
   algorithm, or a test assertion. A snippet that merely restates a named edit or
   repeats code already present in the canonical plan adds review surface without
   adding evidence.
2. **Prefer findings over repeated diffs in plan-review responses.** State the
   finding, its effect, and a suggested plan-level correction. The
   next canonical plan revision incorporates the correction; it does not need a
   second copy in the review comment.
3. **Keep revision history out of the implementation handoff.** When a planning
   thread becomes too large to review, preserve only the latest complete plan in
   the authorized handoff. Preserve historical discussion unless its removal is
   authorized and consistent with repository policy. Request another review when material decisions
   changed; shortening the document alone need not reset its status. Never retain a partial amendment or a review as the canonical plan.
4. **Improve artifact quality where it helps.** Simplify repeated code, pasted
   diffs, or redundant snippets that obscure a decision. Continue independent
   implementation when the affected design choices are already clear.

### Orchestration Pattern

```
Round 1: Review all 6 plans in parallel → 3 GO, 3 NOGO
Round 2: Revise 3 NOGO plans in parallel → re-review → all GO
Round 3: Review revised plans → all GO
Round 4: Fix minor findings → post final task descriptions
```

**Key insight:** Launch reviews in parallel for speed. Only re-review plans that changed.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Inheriting prior reviews as plans | Code-reviewer-mimo-pro confused prior review text as the plan | Agent treated the review verdict text as the plan artifact | Always clearly label the PLAN artifact and instruct agents to never treat review text as the plan |
| Spawning all agents in single JSON string | Tool call with JSON string instead of parsed object | Invalid parameters error | Use proper spawn_agents format with agents array |
| Single round review | Reviewing plans once without iteration | Plans had major findings that needed revision | Re-review material revisions; choose rounds from unresolved findings |
| Repeated code and review diffs | Reposted large snippets in the plan and then repeated them in review/amendment comments | The canonical handoff became hard to navigate and reviewers spent rounds comparing duplicate artifacts rather than the decision | Keep one canonical plan; use prose-first planning and reference corrections from reviews instead of reposting diffs |
| Amendment that changes validation policy only | A revised plan added a policy amendment, a new requirements identity, and an inside-out design for a different subject | The revision did not reach the previous scope findings, kept a stale binding beside the new identity, and dropped most of the issue dependency set | Run the rebinding check in Phase 1a on each amendment: the policy change is not the scope fix, and the issue body stays the requirement authority |
| Grading specificity by the number of citations | A plan cited many files, symbols, and line ranges, so the reviewer gave a high completeness and handoff grade and started the proof step for some citations only | Specific text reads as verified evidence, but a citation can be absent, moved, or say the opposite | Run the Phase 2 locator check on every cited range before any grade, and bind each result to the revision that you read |
| Crediting a revision on its summary text | A re-review accepted the prior review's tree claims and the plan's fix list from their text | The prior review asserted a false fixture-missing claim, and the plan's fix premises were unverified, so the fixes were credited without evidence | Run the Phase 2b check: prove each prior review claim and each fix premise against the tree before the re-review verdict |

## Results & Parameters

### Rubric Template

```
## 🔍 Plan Review (Round N — Strict Rubric)

**Verdict: GO|NOGO**

### Requirements Alignment
<mapping of each AC to plan steps>

### Locator Check
<cited path, symbol, or line range: present, moved, absent, or contradicted — bound to the read revision>

### Grade: A|B|C|D|F
<critical/major/minor finding counts>

### P1-P7
<per-principle findings>

### Prior Findings Resolution
<for round N-1: how each finding from round N-1 was addressed>
```

### Optional Verdict Format

When a consuming workflow expects GO/NOGO, use its required format. Otherwise,
a concise assessment with actionable findings is sufficient. The source workflow used:
```
Verdict: GO — Plan is sound and ready to implement.
Verdict: NOGO — Plan needs changes before implementation (explain what in the review above).
```

### Typical Round Budget

| Phase | Agent Spawns | Time |
|-------|-------------|------|
| Round 1 review | N code-reviewer-mimo-pro (parallel) | ~2 min |
| Round 1 results | Post N reviews via basher | ~1 min |
| Round 2 revision | M basher agents for NOGO plans | ~2 min |
| Round 2 review | M code-reviewer-mimo-pro (parallel) | ~2 min |
| Final compilation | N basher agents for task descriptions | ~2 min |

## Verified On

| Project | Context | Details |
|---------|---------|--------|
| example-org/inference-service | Epic #81 — 6 interrelated GitHub issues for CPU endpoint manager | Reviewed 6 plans across 4 rounds; 3 plans needed 1 revision cycle; all plans eventually passed |
| example-org/release-system | A revised plan for a release-integration issue, reviewed at round 0 of 3 | The plan bound two different requirements identities, and its own binding text said the following section described a previous epoch. The Requirement map added three rows that the issue body never stated, and the plan named 4 of the 15 issue dependencies. Result: one no-go with the conflict as the primary finding, no graded verdict for the artifact, and the remedy named as replanning from the current issue body. |
| isolated automation planning run | Oversized canonical plans and repeated review artifacts were compacted to one body-level plan before a clean NOGO re-review | Verified operational cleanup and plan-state reset |
| private repository, snapshot-restore investigation | Round 0 of 3 on a plan that cited about thirty paths and ranges across scripts, a build tool, a cluster profile, and a cookbook | About ten batched reads proved every cited path, symbol, and line range before the grade. The reviewer first wrote an unproven count of verified citations and corrected it to a factual list. Result: GO with zero critical and zero major findings, and three minor findings. |
| private repository, readiness-dependency plan re-review | Iteration 1 of 3 on a plan with two blocking findings | The reviewer re-checked the prior review's blocking findings, one false fixture-missing claim, and each fix premise plus line anchor against the tree before crediting the revision. Result: the re-review credited the revised plan without trusting either artifact. |
