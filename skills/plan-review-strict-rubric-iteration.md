---
name: plan-review-strict-rubric-iteration
license: BSD-3-Clause
description: "Improve implementation plans with relevant engineering principles and actionable review findings. Use for design tradeoffs, incomplete handoffs, revisions that need another review, plan revisions whose amendment block or binding block carries a stale or superseded requirements identity, plan revisions after an owner directive changes an acceptance criterion mechanism or claims a carve-out from another plan (including a closure condition that scopes diagnostic audit greps to the retained survivors), plans whose file, symbol, or line locators must be proved against the tree before a verdict, plans whose cited single-line literals must be proved to bind the named entity rather than a sibling call, plans whose hosted-run failure claims or file exclusions must be proved from the run's per-node job log, and plans whose immutability or no-writer claims must be proved by enumerating the field write surface, and plans whose frozen or unchanged file list cites paths that are absent from the tree, plans that reuse a strict required-set gate for a variant whose contracted failure path is a fallback that must never fail closed, and plans whose lone, only, zero, or all call-site claim must be proved with a bare-identifier search over argument and assignment forms, and plans whose closed status, reason, or error set is derived from an existing reader or loader and must be distinguishable per state."
category: architecture
date: 2026-06-11
version: "1.13.0"
user-invocable: false
verification: verified-local
tags: [plan-review, architecture, github-issues, design-docs, rubric, requirements-identity, amendment-rebinding, stale-binding, dependency-set-drift, issue-deduplication, locator-verification, citation-verification, claim-verification, false-completion, owner-directive, mechanism-rebind, cross-plan-carveout, capability-gate, fail-closed, hosted-evidence, run-log-verification, failure-attribution, carve-out-closure, audit-grep-scope, survivor-allowlist, residual-erasure-sweep, advisory-vs-blocking, sibling-binding, literal-line-binding, enclosing-call, immutability-claim, negative-write-path, write-surface-proof, command-union, persistence-write-path, freeze-list, absent-citation, vacuous-constraint, stale-issue-inventory, strict-gate-reuse, required-item-lifetime, fallback-waiver, never-fail-closed, checkpoint-boundary, usage-count-claim, exhaustiveness-claim, bare-identifier-search, keyword-literal-grep, dict-item-assignment, call-site-inventory, closed-classification-surface-proof, reader-error-surface, distinguishable-states]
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
| **Date** | 2026-12-29 |
| **Objective** | Add the directive-mechanism check: verify the requirement map against the current acceptance criterion after an owner directive changes its mechanism, restore scope the earlier mechanism made obsolete, and prove a claimed carve-out against the owning plan. |
| **Version** | 1.5.0, minor bump: a directive-changed criterion can leave superseded mechanism rows and a dead scope half in the map, and a carve-out claim can disagree with the owning plan (carries the 1.4.0 locator check). |
| **Verification** | verified-local: one independent plan-review round on a revision after an owner directive changed one criterion from an operator opt-in to automatic capability detection. |
| **Date** | 2026-12-29 |
| **Objective** | Add the hosted-run evidence check: prove each claimed failure set and file exclusion from the cited run's per-node job log. |
| **Version** | 1.6.0, minor bump: an honestly recorded red run can carry a false failure-area claim, so phase 2 proves hosted failure claims from the job log (carries the 1.5.0 directive-mechanism check). |
| **Verification** | verified-local: one round-1 plan review found a false "no failure is in <file>" claim in the plan's hosted-evidence section; the job log showed four failed nodes in that file, including the plan's own RED node. |
| **Date** | 2026-12-29 |
| **Objective** | Add the carve-out closure check: verify that a closure condition's diagnostic audit greps name the allowed survivors and the owning task, require zero matches elsewhere, and have no residual erasure demand in another plan section. |
| **Version** | 1.7.0, minor bump: a closure-condition audit grep can still demand zero matches across the retained carve-out sites, or another section or test can still demand their deletion (carries the 1.6.0 hosted-run check). |
| **Verification** | verified-local: one read-only closure check of a required finding verified two diagnostic audit greps against the tree, the carve-out boundary, and the plan sections; it found zero blocking residuals and one advisory test-scope note. |
| **Date** | 2026-12-29 |
| **Objective** | Add the sibling-binding check: prove that a cited single-line literal belongs to the named entity, not to a sibling call or assignment with the same literal value, and check that range boundaries belong to the claimed block. |
| **Version** | 1.8.0, minor bump: a cited line can hold the exact literal of the claim inside a different sibling binding, so phase 2 reads the enclosing statement and resolves the entity argument (carries the 1.7.0 carve-out closure check). |
| **Verification** | verified-local: one round-1 independent plan review found a file-mode literal at the cited line inside a sibling directory's setup call; the named directory's call used the same literal on a later line, and the finding closed the review as a minor required invalid-reference finding. |
| **Date** | 2026-12-29 |
| **Objective** | Add the negative write-path check: prove a claim that a field is set only at creation or that no command changes it by enumerating every reachable write surface. |
| **Version** | 1.9.0, minor bump: a cited record-shape range proves shape only, so phase 2 enumerates the command union, construction sites, copy/update path, and persistence write path before accepting an immutability claim (carries the 1.8.0 sibling-binding check). |
| **Verification** | verified-local: one independent plan review proved an immutability claim for a policy field at the pinned base across the command union, construction sites, update-dict merge path, and persistence rewrite, and found no missed write path. |
| **Date** | 2026-12-29 |
| **Objective** | Add the freeze-list absence branch: classify each absent citation by its role in the plan before you grade it. |
| **Version** | 1.10.0, minor bump: a plan can repeat a stale frozen-file list from the issue body and call it "verified unchanged", so phase 2 treats absence in a freeze list as satisfied and absence in an action target as a missing prerequisite (carries the 1.9.0 negative write-path check). |
| **Verification** | verified-local: one round-0 plan review proved a five-path frozen list against the tree, found three absent paths, and returned GO with one minor wording finding because absence satisfies the leave-unchanged constraint. |
| **Date** | 2026-12-29 |
| **Objective** | Add the strict-gate fallback check: verify that a reused strict required-set gate can accept a plan's never-fail-closed fallback path and that the waiver names the exact required items it waives. |
| **Version** | 1.11.0, minor bump: a required-item set that spans a checkpoint or restart boundary and a waiver written as a category label can make a strict gate refuse the fallback path (carries the 1.10.0 freeze-list absence check). |
| **Verification** | verified-local: one round-0 plan review of a plan that required five timing phases across a capture and restore boundary and accepted a fallback that waived a category of phases; the review recorded a minor finding to name the exact waived items. |
| **Date** | 2026-12-29 |
| **Objective** | Add the count-claim check: prove a lone, only, zero, or all call-site claim with a bare-identifier search that finds argument and assignment forms. |
| **Version** | 1.12.0, minor bump: a cited call site can be real while the quantifier is false, because a search for the quoted keyword literal misses a dict-item assignment, so phase 2 proves usage-count claims with the bare identifier (carries the 1.11.0 strict-gate fallback check). |
| **Verification** | verified-local: one round-0 plan review found a plan's "lone keyword-argument call site" claim for a parameter false; the bare-identifier search found a second site that assigned the parameter as a dict item. |

| **Date** | 2026-12-30 |
| **Objective** | Add the classification-surface check: prove that an existing reader, helper, or loader can produce every claimed state of a closed status or reason contract, and that the plan names the detection mechanism for any state the reader collapses. |
| **Version** | 1.13.0, minor bump: a plan can derive a closed status, reason, or error set from a reader whose error surface collapses the states, so phase 2 proves the reader's actual error and return surface, not its signature, and refuses message-text classification (carries the 1.12.0 count-claim check). |
| **Verification** | verified-local: one round-0 independent plan review of a plan whose closed status contract depended on an existing loader that raised one exception type for both a missing file and a failed descriptor check; the review required the plan to name a detection mechanism per state before any grade. |

## When to Use

- Reviewing implementation plans for GitHub issues before coding begins
- An epic has multiple interrelated child issues that need coordinated plan approval
- A plan has material risks or missing decisions that review could clarify
- You want to apply software engineering principles as concrete review criteria
- You need iterative refinement: write plan → review → fix findings → re-review
- You review a plan revision, and the plan carries an amendment block, a binding block with a requirements identity, or a changed validation policy
- A plan names a dependency set, a scope list, or a requirement map, and the issue body changed since the previous revision
- An owner directive changes the mechanism of an acceptance criterion, for example from an operator opt-in or a check removal to automatic capability detection
- A plan states a sequencing contract that carves work out of another plan, and names the symbols, call sites, or test sites that stay, flip, or are removed
- The plan cites files, symbols, or line ranges, or it claims that the current code already satisfies a requirement
- The plan cites a property of a named entity at one line that holds a literal inside a routine with repeated sibling calls or assignments, and sibling bindings share the same literal values
- The plan states that a field or record property is set only at creation, or that no command or write path can change it
- The plan records a hosted CI or nightly run as red and states which areas, files, or nodes failed, or that no failure is in a cited file
- A review finding's closure condition requires diagnostic audit greps to allow only the named survivors of a carve-out and zero matches elsewhere
- A revised plan keeps a helper in one step while another step, acceptance criterion, or test still demands its deletion
- The plan repeats a frozen, unchanged, or out-of-scope file list from the issue body and calls the list verified
- A plan reuses an existing strict required-set gate (a check that refuses registration or acceptance when required events, phases, or fields are missing) for a new variant whose contract says a failure falls back to normal operation and must never fail closed
- A required-item set includes items emitted on both sides of a checkpoint, snapshot, or restart boundary, or a fallback acceptance branch waives a category of required items without naming them
- The plan claims a lone, only, zero, or all call site for a symbol, parameter, or flag, or bases that count on a search for one quoted keyword-argument literal
- A plan derives a closed status, reason, or error set from an existing reader, helper, or loader, and the issue requires one state to be distinguishable from another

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

# Read the enclosing statement around a single-line literal citation
sed -n "$((line-8)),$((line+8))p" <cited path>

# Prove a cited hosted-run failure claim from per-node FAILED lines
gh run view <run-id> --repo {owner}/{repo} --json conclusion,headSha,jobs
gh run view --job <job-id> --repo {owner}/{repo} --log | grep -E 'FAILED tests/'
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
   - Security relaxation: when a plan replaces a fail-closed check with a tolerated capability error, prove from the platform semantics that the tolerated error makes the guarded state impossible (for example, an unsupported extended-attribute list means no stored ACL can exist). Confirm that other errors keep the existing fail-closed reply, that rejection still fires on a capable system, and that every exception type caught by the replaced clause stays caught or has a named disposition.
   - Strict gate reuse: when a plan reuses a strict required-set gate for a variant with a never-fail-closed fallback, check that every required item is producible on the gate path and that the waiver names the exact items it removes. Apply the Phase 2 step 12 checks before you grade the verification plan and the stage handoff.
   - Verification plan: copy-paste-run commands
   - Stage handoff: implementer has everything needed

3. Assess the evidence and tradeoffs directly. Avoid default-failure grading or a score threshold unless an external consumer requires it.

#### Phase 1a: Rebind Amendment Revisions to the Issue Body

Run this phase when the artifact declares an amendment, a requirements identity, or a changed validation policy, or when an owner directive changed an acceptance criterion or the plan claims a carve-out from another plan. The issue body is the requirements authority. A plan-written requirement map is not.

1. Compare every requirements identity in the artifact. If the plan states two different values, or if any section says its own binding describes a previous epoch, the binding check fails. Report one no-go that names the conflict; do not select a graded verdict for the whole artifact.
2. Compare the artifact against the issue body alone:
   - **Dependency set:** list the issue Dependencies and the artifact Required dependencies. A dropped dependency or an undeclared one that gates the design is a requirements-alignment finding.
   - **Requirement map:** remove each requirement-map row that the issue body does not state. A row that changes the subject of the issue is a P2/YAGNI finding.
   - **Scope list:** confirm that every Scope bullet has a plan step and a named artifact. A narrowed bullet, such as an operator-procedure list that loses items, is a silent scope reduction.
   - **Deduplication section:** confirm that no plan step re-owns work that the issue transfers to another issue. A re-owned transfer is a requirements-alignment and Non-goal conflict.
   - **Acceptance criteria:** name the test or command that proves each criterion. A criterion with no named check is a verification finding.
3. Compare the plan revision with the previous revision. List each decision that the new revision changes, adds, or drops, and check that the new revision addresses each one. A policy change does not discharge a scope finding.
4. Do not rebuild an asserted integrity hash. If a recomputation does not match, report the limit and base the finding on the text of the artifact.
5. When an owner directive changes the mechanism of an acceptance criterion, compare each requirement-map row with the current criterion text. Report a row that still assumes the superseded mechanism, for example deletion where the criterion now requires a live check, or an operator opt-in variable where the criterion requires automatic capability detection. Confirm that a criterion half or test half made obsolete by the earlier mechanism returns to live scope with a named test; a map that keeps it out of scope is a stale mapping.
6. When the plan claims a carve-out from another plan, read the other plan's owning step and its test classification note. Confirm that the boundary agrees on every symbol, call site, and test site that stays, flips, or is removed. A disagreement between the plans is a requirements-alignment finding.
7. When a finding's closure condition requires audit commands to respect a carve-out, read each audit command comment as part of the contract. It must name the allowed survivors (by path and line or by symbol, such as a helper definition and its two call sites), name the owning task, and require zero matches elsewhere. A comment that requires zero matches everywhere contradicts the carve-out. Run the exact grep on the current tree and classify each match:
   - allowed survivor at a cited site;
   - removed by the plan: a match outside the allowlist that a removal step deletes (for example a policy-era shim);
   - missed survivor: a match outside the allowlist that no removal step covers. This result is a finding.
   A cited survivor coordinate that moved by one or two lines is a minor locator note unless the closure condition depends on the coordinate.
8. Sweep the plan for residual erasure demands against the carve-out. Read every removal step, acceptance criterion, behavior test, and validation note that touches the carved-out code. A section that still requires deleting the retained sites conflicts with a section that keeps them. When a behavior test uses an unscoped phrase such as "no call to X" but carries a scoping clause that reconciles it with the carve-out (for example, the assertion applies only to the touched paths), record an advisory that asks for the scope to be explicit. Use a blocking residual only when the text clearly requires deleting the retained sites. Give the closure verdict per claim (resolved, partial, or still_present) and keep blocking residuals separate from advisory items.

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
8. **Prove hosted-run failure claims.** When the plan cites a failed hosted run and states
   the failed areas, the failed files, or an exclusion such as "no failure is in <file>",
   read the failing job log and extract the per-node `FAILED` lines. Do not use the run
   conclusion or the plan's area summary as proof: the plan can record the run as red
   correctly and still state a false file attribution. A false exclusion that omits
   failures in the reviewed file, including the plan's own RED node, is an
   unsupported-claim finding that requires a restatement of the evidence section. Do not
   waive it because the plan marks the run as out of scope. Confirm that the cited head is
   the intended revision and an ancestor of the review base; an accurate per-node log can
   also add hosted proof for the plan's root cause.
9. **Prove that a cited literal binds the named entity.** A cited line can contain the
   exact literal of the claim (a mode, constant, flag, or message) while the enclosing
   statement or call belongs to a different sibling: repeated setup calls or table rows
   often share the same literal argument values. For a single-line or fragmentary literal
   citation, read the enclosing statement or call and resolve the argument that names the
   claimed entity (path, key, directory, variable, or record). Report the citation as
   "present at a different location" when the literal match sits under another sibling,
   and give the line whose enclosing statement names the claimed entity. Also check that
   the first and last lines of a cited range belong to the claimed block: a start line
   that is the tail of a preceding statement, or an end line that is a following import
   or comment, is a minor range note when the named fact is still inside the range.
10. **Prove negative write-path claims by enumerating the write surface.** When the plan
    states that a field is set only at creation, or that no command changes it, the cited
    record-shape range proves shape only. A single cited range cannot prove a universal
    negative. Enumerate the write surface for that field at the read revision and record
    each result:
    - the typed command set or discriminated union: no command variant carries or mutates
      the field; confirm that a cited command list is the complete union;
    - every construction site of the record type: the field is set at creation sites only;
    - the copy or update-merge path: the field is absent from every update mapping that is
      merged into a prior record;
    - the persistence write path: the store rewrites the full projection from the validated
      record map, or an in-place update cannot set the field.
    One reachable write site refutes the claim. When all four surfaces are clean, the claim
    holds; cite each surface and its result in the review.
11. **Classify an absent citation by its role before you grade it.** A cited path can be
    absent from the tree while the citation is correct. Read the plan sentence that cites
    the path:
    - **Action target.** The plan tells the implementer to modify, create, test, or consume
      the path. An absent path is a missing prerequisite. Record it as an absent key
      locator; the plan cannot get GO.
    - **Freeze or scope boundary.** The plan says the path stays unchanged, frozen,
      untouched, or out of scope. Absence satisfies the constraint. Record the locator as
      absent and satisfied. Keep the verdict.
    - **Verified wording.** When the plan calls a freeze list "verified unchanged", report
      a minor concreteness finding: the wording claims a check that the plan did not do.
      Ask the plan to restate each entry as present and unchanged, or absent and stay
      absent. The restated entry prevents a boundary test or guard from targeting a path
      that does not exist. Do not block the plan when no step needs the path.
    - **Issue-inherited list.** When the plan copies the freeze list from the issue body,
      name that origin in the finding. The issue body stays the requirements authority.
      Do not attribute the stale entries to the plan's own verification.
12. **Prove that a reused strict gate can accept the fallback path.** When a plan reuses a
    strict required-set gate for a new variant, and the contract for that variant says a
    failure falls back to normal operation and must never fail closed, check two items:
    - **Required-item lifetime.** For each required item, name the process that emits it.
      An item emitted before a checkpoint, snapshot, or restart boundary reaches a gate
      that runs on the later side only when the record that carries it crosses the
      boundary. If no record crosses the boundary, the required set cannot be satisfied
      on the restore path. Report an unsatisfiable required set as a verification
      finding.
    - **Waiver enumeration.** Read the fallback acceptance branch. It must name the exact
      required items that it waives. A category label such as "restore-specific phases",
      "startup checks", or "optional fields" leaves the membership to the implementer:
      an item that the fallback process never emits can stay required, so the gate
      refuses the fallback path and the never-fail-closed contract fails. Report a
      category label as a handoff and concreteness finding that asks for the exact item
      list, and state which required items the fallback path can never emit.
13. **Prove count and exhaustiveness claims with the bare identifier.** A claim that a
    symbol, parameter, or flag has a lone, only, zero, or all call sites is a quantifier
    claim. A proof of the cited site does not prove the quantifier. Search the bare
    identifier over the changed surface, not only the literal form quoted in the plan. A
    search for the keyword-argument literal (`flag=True`) misses a dict-item assignment
    (`kwargs["flag"] = True`), a `**` mapping, and a variable that carries the value to a
    later call. Read each hit and classify it as a real usage, a definition, a doc mention,
    or a test mention. One real usage outside the cited set refutes the claim: report the
    missed site with its line, and ask the plan to name that site or state the decision
    that covers it. When every hit is a definition or a mention, the claim holds; cite the
    search and the classification in the review.

14. **Prove the closed-classification reader's error and return surface.** When a plan derives a closed status, reason, or error set (a closed enum, an explicit status contract, or a bounded probe outcome) from an existing reader, helper, or loader, prove that the reader can produce every claimed state before grading:
    - **Read the reader's full surface, not its signature.** Every exception type it raises, every return value it emits, and every descriptor check or validation path sit between the filesystem state and the exception text. A signature, docstring, or error-type field is not proof.
    - **Prove each claimed state is independently distinguishable.** A state that the reader collapses into one exception or return value, for example "missing" and "unreadable" both raised as one `PermissionError` that differs only in message text, is not producible by that reader. The plan must name a separate detection mechanism that distinguishes the states: a direct stat or descriptor-anchored read before the reader runs, a pre-check, or a reader rewrite. The mechanism must be testable: a test drives the real reader into the state and asserts the closed reason.
    - **Name the mechanism that produces each closed reason.** The plan must say whether the closed reasons come from the reader, a pre-check, or a new probe, and must name the per-state mechanism. A plan that leaves classification to the implementer is a handoff and concreteness finding.
    - **Do not classify by message text.** A reason that depends on splitting one reader's message string is not a closed contract: the reader can change its message and silently reclassify every caller.
    A reader that cannot produce a required state, or a plan that names no mechanism, is a blocking concreteness finding: the plan cannot get GO until the mechanism is named.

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
4. Run the Phase 2 locator, sibling-binding, hosted-run, negative write-path, absent-citation, strict-gate fallback, count-claim, and classification-surface checks again on a revised plan. A revision can add new locators, move existing ones, change a failure claim, change an immutability claim, repeat a stale freeze list, change a fallback waiver, or change a usage-count claim.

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
| Capability-gate rewrite that drops a caught exception type | A plan replaced a fail-closed check with a contract that named the new tolerated error and "any other OSError" but omitted the AttributeError that the replaced clause caught | The new error taxonomy looked complete, but a platform without the call would raise an uncaught AttributeError instead of failing closed | When a plan replaces a catch clause, compare the new contract with the replaced clause and check that every previously caught exception type stays fail-closed or has a named disposition |
| Trusting a plan's failure-area summary because the run was recorded as red | Accepted the plan's hosted-evidence sentence that no failure was in the reviewed test file, because the run conclusion matched the honest-red record | The conclusion was correct but the file attribution was false: the job log had four failed nodes in the reviewed file, including the plan's own RED node | Extract the per-node FAILED lines from the failing job log and compare them with each failure-set and exclusion claim |
| Audit grep that demands zero matches everywhere | Accepted the validation-block grep because it matched the closure condition's command shape | The comment still required zero matches in the whole tree, so the audit fails on the retained carve-out sites after the planned edits | Read the audit comment as part of the contract: name the survivors and the owning task, and require zero matches only outside them |
| Residual erasure demand left in another section | Accepted the plan because its removal step kept the retained carve-out sites | Another step, acceptance criterion, or behavior test still required deleting the same sites, so the revision contradicted its own carve-out | Sweep removal steps, acceptance criteria, behavior tests, and validation notes for residual erasure demands against the carve-out |
| Unscoped test phrase treated as a blocking contradiction | Flagged a behavior test with an unscoped "no call" phrase as a conflict with the carve-out | The test carried a scoping clause that excluded the retained path, so the text did not clearly require deleting the retained sites | Treat a reconciling scoping clause as advisory and block only when the text clearly requires deleting the retained sites |
| Literal match accepted as the cited claim | A plan cited a file-mode literal on a named directory at one line, and the literal appeared at that line, so the review accepted the locator | The line was the mode argument of a sibling directory's setup call in the same routine; the named directory's call used the same literal on a later line | Read the enclosing call or assignment and resolve the argument that names the claimed entity before you accept a single-line literal citation |
| Record shape accepted as proof of immutability | The plan cited the record definition and its two creation literals to claim that no command changes the field | The cited range proves the field shape and the creation values only; it cannot prove the absence of a write path | Enumerate the field write surface: command union, construction sites, copy/update merge path, and persistence write path; one reachable write site refutes the claim |
| Absent path in a frozen list graded as a missing locator | A plan cited five frozen paths as "verified unchanged"; three paths were absent, and the review had only the rule that an absent key locator blocks GO | A freeze-list entry cannot be a key locator because absence satisfies the leave-unchanged constraint; the plan's verified claim was still false | Classify an absent citation by its role: an action target blocks GO; a freeze-list entry keeps the verdict with a minor wording finding that restates the path as absent |
| Fallback waiver trusted from a "never fail closed" claim | Accepted a plan that reused a strict required-phase gate and waived a category of phases on the fallback path | The required set included phases a fallen-back start never emits, and the category waiver did not name them, so the gate could refuse the fallback path | Name the exact required items the fallback waives and check that the reporting process can emit every required item that spans a boundary |
| Count claim accepted from the quoted call form | A plan claimed a lone keyword-argument call site for a parameter and cited its real line; the review confirmed the cited line and accepted the count | The search matched the quoted keyword form only; a second site assigned the parameter as a dict item (`kwargs["flag"] = True`) before it reached the call, and the plan had no decision for that site | Search the bare identifier, not the literal form quoted in the claim; a real cited site does not prove a lone, only, zero, or all claim |
| Classification accepted from the reader's signature | A plan mapped absent and unreadable file states onto one reader exception and relied on the message text to tell them apart; the review proved the cited reader line and accepted the classification | The cited signature proves the argument shape only; the reader raised one exception type for both states, and the message text that distinguished them is not a contract | Read the reader's full error surface before grading; a state the reader collapses requires a named detection mechanism, not a message split |

## Results & Parameters

### Rubric Template

```
## 🔍 Plan Review (Round N — Strict Rubric)

**Verdict: GO|NOGO**

### Requirements Alignment
<mapping of each AC to plan steps>

### Locator Check
<cited path, symbol, or line range: present, moved, absent, or contradicted — bound to the read revision>

### Hosted-Run Check
<cited run conclusion, head, per-node failed set, and exclusion claims: confirmed, contradicted, or unverified — bound to the job log>

### Grade: A|B|C|D|F
<critical/major/minor finding counts>

### P1-P7
<per-principle findings>

### Prior Findings Resolution
<for round N-1: how each finding from round N-1 was addressed>
```

### Carve-out Closure Check

```text
Audit comment:  allowed survivors (site or symbol), owning task, zero matches elsewhere
Grounding:      run the exact grep on the current tree; classify each match as allowed, removed by plan, or missed survivor
Residual sweep: removal steps, acceptance criteria, behavior tests, validation notes
Ambiguity:      advisory when a scoping clause reconciles the wording; blocking only when it clearly requires deleting the retained sites
Verdict:        per claim — resolved, partial, or still_present; blocking residuals separate from advisory items
```

### Sibling-Binding Check

```text
Cited line:    read the enclosing statement or call, not only the cited line
Named entity:  resolve the path, key, directory, variable, or record argument at that statement
Sibling match: same literal under a sibling binding -> present at a different location; give the entity's line
Range boundary: first and last cited lines belong to the claimed block; boundary drift is a minor range note
```

### Negative Write-Path Check

```text
Claim:            field X is set only at creation, or no command changes X
Surfaces to prove (bound to the read revision):
  1. command union:      no command variant carries or mutates X; the cited command list is the complete union
  2. construction sites: X is set at creation sites only
  3. copy/update path:   no update mapping merged into a prior record carries X
  4. persistence write:  full-projection rewrite from the validated map, or an in-place update cannot set X
Result:           any reachable write site refutes; all four surfaces clean proves the claim
Record:           each surface and its result in the review
```

### Frozen-List Absence Check

```text
Cited path:        absent from the tree
Plan sentence:     read the sentence that cites the path
Action target:     modify, create, test, or consume -> absent key locator -> no GO
Freeze boundary:   leave unchanged, frozen, untouched, out of scope -> absence satisfies the constraint -> keep the verdict
Wording finding:   "verified unchanged" on an absent path -> minor concreteness finding; restate as present and unchanged, or absent and stay absent
Origin:            list copied from the issue body -> name the origin in the finding
```

### Strict-Gate Fallback Check

```text
Reused gate:    the strict required-set gate the plan reuses, and the variant that activates it
Required items: each item and the process that emits it
Boundary:       an item emitted before a checkpoint, snapshot, or restart boundary needs a record that crosses it
Waiver:         exact item list the fallback branch waives; a category label is a finding
Result:         every required item is producible on the gate path, or the finding names the item and the path
```

### Count-Claim Check

```text
Claim:      lone | only | zero | all call sites for <symbol, parameter, or flag>
Search:     bare identifier over the changed surface, not only the quoted literal form
Forms:      keyword argument | dict-item assignment | ** mapping | variable forwarded to a call | positional
Hits:       classify each as real usage, definition, doc mention, or test mention
Verdict:    a real usage outside the cited set refutes the claim; cite the missed site and its line
```

### Classification-Surface Check

```text
Closed set:    the bounded status, reason, or error set the plan derives for a caller
Reader:        the named reader, helper, or loader, and its actual error/return surface
States:        one line per claimed state: which surface event produces it, or the
               separate mechanism the plan requires for that state
Mechanism:     per state: reuse the reader, pre-check before it, or new reader; name it
Test:          the test that drives the real reader into each state and asserts the closed reason
Result:        every claimed state is producible and testable, or the plan names the mechanism per state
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
| isolated planning review | Independent round-2 review of a plan revision after an owner directive changed one acceptance criterion from an operator opt-in to automatic capability detection | Proved every cited path and line range against the tree; checked the requirement map against the current criteria, the cross-plan carve-out against the owning plan, the capability-gate semantics, and the four planned tests. Result: pass with no blocking finding and three non-blocking advisories. |
| private repository, issue-plan review round | Round-1 review of a verification-and-closeout plan with one partial-RED criterion | The plan recorded the latest nightly as red but stated that no failure was in the reviewed test file. The job log showed four failed nodes there, including the plan's own RED node. Result: NO-GO with one required minor unsupported-claim finding; the corrected attribution also corroborated the plan's root cause. |
| isolated planning review | Closure verification of one required finding on a revised plan with two diagnostic audit greps and a retention carve-out | Ran the exact greps on the tree, confirmed the survivor allowlists and the removal of the non-survivor match, swept all plan sections for residual erasure demands, and classified one unscoped behavior-test phrase as advisory. Result: resolved with zero blocking residuals. |
| private repository, issue-plan design-record review | Round-1 review of a prose-only design-record plan whose evidence block cited a file-mode literal on a named directory and two boundary-inclusive line ranges | The literal appeared at the cited line inside a sibling directory's setup call; the named directory's call used the same literal on a later line. Result: NO-GO with one minor required invalid-reference finding; the remaining code anchors verified exactly. |
| private repository, documentation architecture plan review | Independent round-1 review of a plan for a registry architecture page that claimed a policy field is set only at creation and no command changes it | Enumerated the four write surfaces at the pinned base: the discriminated command union had no policy command, the only constructor was the bootstrap record, update mappings never carried the field, and the store rewrote whole projections. Claim held; review returned GO with one nonblocking citation-drift note. |
| private repository, issue-plan review round | Round-0 review of a plan that repeated a five-path frozen file list as "verified unchanged" | Proved the frozen list against the tree: two paths were present and three were absent. The other cited file, symbol, and line anchors verified exactly. Result: GO with one minor wording finding to restate the list as two unchanged paths and three absent paths. |
| isolated planning review | Round-0 review of a plan that reused a strict timing gate for a restore path with a never-fail-closed fallback | The required set contained five phases emitted on both sides of a capture and restore boundary, and the fallback branch waived a category of phases without an exact list. The review recorded a minor finding to name the exact waived items; result: GO with three minor findings. |
| private repository, issue-plan review round | Round-0 review of a plan that claimed one keyword-argument call site for a parameter and cited its real line | The bare-identifier search found a second usage that assigned the parameter as a dict item on a recovery-commit path. The plan had no decision for that path. Result: GO with one minor concreteness finding to name the second site or state its disposition. |
| private repository, issue-plan review round | Round-0 review of a plan whose closed status contract depended on an existing loader that raised one exception type for both an absent file and a failed descriptor check | The review refused to grade the plan until it named the detection mechanism per state, and it required a test that drives the real reader into each state and asserts the closed reason. Result: NO-GO with one required concreteness finding. |
