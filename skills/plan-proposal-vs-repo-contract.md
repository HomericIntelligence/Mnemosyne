---
name: plan-proposal-vs-repo-contract
license: BSD-3-Clause
description: "Reconcile an issue's proposed mechanism with the repository contract when you write a canonical plan. Use when the Proposed section names an environment variable, endpoint constant, credential path, or file layout that is absent from the base tree or contradicts the documented contract, when an acceptance criterion fixes a runtime artifact that differs from the canonical store, or when the plan must show the reviewer each departure from the issue text."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - issue-plan
  - plan-authoring
  - acceptance-criteria
  - issue-proposal
  - repository-contract
  - deviation-record
  - established-mechanism
  - runtime-artifact
  - credential-store
  - shell-wrapper
---

# Plan: Reconcile the Issue Proposal with the Repository Contract

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Write a canonical plan that satisfies the acceptance criteria with the repository's established mechanism when the issue's proposed design conflicts with verified repository evidence. |
| **Outcome** | Operational: the plan keeps every acceptance criterion, replaces an absent or contradicted proposed mechanism with the established mechanism, and records each departure from the issue text with evidence. |

An issue body has two different kinds of text. The acceptance criteria are the requirements. A
"Proposed" or design section is a suggestion that must pass the same evidence check as an earlier
plan. When the proposal names a mechanism that does not exist at the base commit, or that
contradicts a documented contract, the criteria still bind. Do not copy the proposal name into
the plan. Do not silently drop it either: the reviewer reads the plan against the issue text.

## When to Use

- The issue's Proposed section names an environment variable, endpoint constant, credential path,
  or file layout that is absent from the base tree.
- A proposed fixed value contradicts a documented contract that says to re-resolve the value from
  a live record after each deployment.
- An acceptance criterion fixes a runtime file path or format that differs from the repository's
  canonical store.
- You write the canonical plan for a two-sided plan review and must give the reviewer each
  departure from the issue text with evidence.
- A planned runtime consumer is a minimal shell wrapper that cannot read the canonical store's
  richer format without a parser.

## Verified Workflow

### Quick Reference

```bash
# 1. Test every proposed mechanism name against the base commit.
git grep -n '<PROPOSED_ENV_VAR>' -- ':!vendor' || echo absent
git grep -n '<PROPOSED_CONSTANT>' -- 'scripts/*' 'src/*' || echo absent
# 2. Find the established mechanism and its documented contract.
git grep -n '<capability>' -- 'scripts/*' 'docs/*' 'src/*'
# 3. Copy the sibling resolution order, override match-check, and write rules.
# 4. Record each departure in a numbered plan section with file:line evidence.
```

### Suggested Approach

1. **Split the issue text by authority.** Treat the acceptance criteria as the requirement set.
   Treat a Proposed or design section as a claim to verify, not as a verified design. Map each
   criterion to a plan step before you read the proposed mechanism.
2. **Check each proposed mechanism against the base commit.** Search for the named environment
   variable, constant, path, or route. Record the result as present, absent, or contradicted.
   Compare a proposed constant with the documented contract for that value. When the contract
   says to re-resolve the value from a published record after each deployment, a fixed literal is
   contradicted even if it worked once.
3. **Adopt the established repository mechanism.** Find the sibling scripts, module docstrings,
   and interface documents that record the canonical resolution chain. Copy the sibling
   resolution order, override match-check, credential lookup, catalog validation, and atomic
   write rules. Do not invent a parallel mechanism to preserve a proposal name that does not
   exist. Cite the sibling and the contract in the plan.
4. **Bridge a criterion-fixed runtime artifact to the canonical store.** When a criterion fixes
   a runtime path or format that differs from the canonical store, keep the criterion. Resolve
   through the canonical chain at setup time, then materialize only the runtime view the
   criterion names, with an owner-only mode and an atomic write. Keep the runtime consumer
   minimal: a POSIX shell wrapper reads the flat file because parsing the richer canonical
   format would add a dependency. State the rotation and refresh rule for the materialized view.
5. **Record the departures in the canonical plan.** Add one short numbered section that lists
   each place the plan departs from the issue text: the proposal clause, the evidence that it is
   absent or contradicted (`file:line`), and the selected established mechanism. Keep the
   acceptance-criterion map unchanged: every criterion maps to the step that satisfies it. The
   reviewer can then assess the substitution instead of reading a silent divergence.
6. **State the operating consequence of the substitution.** A substituted mechanism can change
   an operator action, such as a re-run of the idempotent installer after a deployment record
   changes. Name that action in the plan step and in the documentation step.
7. **Hold the scope.** Do not add work to "fix" the proposal text or to change unrelated
   mechanisms. The issue's criterion set stays the boundary.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Attempt 1 | Planned the environment variable and fixed endpoint named in the proposal | Neither name existed at the base commit, and a fixed endpoint contradicts the documented re-resolve contract | Check each proposed mechanism name against the base commit and the documented contract first |
| Attempt 2 | Substituted the established mechanism without a note | A reviewer compares the plan with the issue text and cannot separate a deliberate reconciliation from a missed requirement | Add a numbered departure section with `file:line` evidence and keep the criterion map unchanged |
| Attempt 3 | Dropped the criterion's flat runtime file because a richer canonical store existed | The criterion named the flat file and required rotation by rewriting one file | Resolve through the canonical chain at setup time and materialize the criterion's runtime view |
| Attempt 4 | Read the richer canonical store from the minimal shell wrapper | The wrapper would need a parser and would no longer be a minimal POSIX shell script | Keep parsing at setup time; the wrapper reads only the materialized flat file |

## Results & Parameters

### Configuration

```text
Proposal check:      grep the base tree for each proposed variable, constant, path, or route
Contract source:     repository docs, module docstrings, sibling installers
Resolution order:    copy the sibling mechanism: record lookup, override match-check, key chain
Criterion artifact:  resolve canonical, materialize runtime view (owner-only mode, atomic write)
Plan record:         numbered "differs from the proposal" section with file:line evidence
Criterion map:       one plan step for each criterion, unchanged
```

### Expected Output

- Each proposed mechanism is marked present, absent, or contradicted with one command result.
- The plan names the established mechanism and the evidence for its selection.
- Each departure from the issue text appears once with its rationale and evidence.
- Every acceptance criterion maps to a step; a criterion-fixed artifact is preserved and bridged
  to the canonical store.

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| Authoring session | Canonical plan prepared and published through an issue-plan review exchange at a fixed base commit | Base-tree checks and contract citations executed; the plan is not implementation evidence. |

## References

- [Verify issue and plan premises before implementing](planning-verify-issue-premise-before-implementing.md)
- [Plan verification commands are dry-run before approval](plan-verification-commands-are-dry-run-before-approval.md)
- [Plan test must match repo runner](plan-test-must-match-repo-runner.md)
- [Derive pin from source of truth, not hardcoded literal](derive-pin-from-source-of-truth-not-hardcoded-literal.md)
