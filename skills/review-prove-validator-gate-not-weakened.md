---
name: review-prove-validator-gate-not-weakened
description: "Prove that a pull-request change did not weaken a validation gate when it makes a failing validator pass. Use when a pull request repairs records or data so an existing structural or semantic validator accepts the tree, when a review cites a base-fail and head-pass run as non-weakening evidence, or when a gate-related change could relax the validator instead of fixing its input."
category: ci-cd
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - pr-review
  - validation-gate
  - gate-integrity
  - non-weakening
  - base-head-proof
  - validator
  - review-evidence
  - fail-closed
---

# Prove a Validation Gate Was Not Weakened

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Prove that a pull request made a failing validator pass by repairing its input, and did not relax the validator or its contract. |
| **Outcome** | Operational. The reviewed head made the validator pass on the repaired records while the base tree still failed, and the validator source and its contract test were unchanged in the diff. |

A validator can fail because its input is wrong or because its rule is too strict. A repair PR
must change the input. A weakening PR changes the rule. The two look the same from a single green
result on the head. Prove the difference from the base and head trees and from the gate diff.

## When to Use

- A pull request repairs committed records or data so an existing validator accepts the tree.
- A review cites a base-fail and head-pass run as evidence that the gate still works.
- The pull request could change the validator, its required-section or field list, its
  configuration, or its contract test instead of, or in addition to, the input.
- You must decide whether a green gate is a real repair or a relaxed rule.

## Verified Workflow

### Quick Reference

```bash
# Fetch the reviewed head and bind both tree identities.
git fetch origin pull/<number>/head
head=<fetched-head-sha>
base=<base-sha>

# Materialize each tree independently. Do not use the working checkout.
rm -rf build/base_tree build/head_tree
mkdir -p build/base_tree build/head_tree
git archive "$base" <validated-dir> | tar -x -C build/base_tree
git archive "$head" <validated-dir> | tar -x -C build/head_tree

# Run the shipped validator against each extracted tree.
<run-validator> build/base_tree   # must fail
<run-validator> build/head_tree   # must pass

# Diff the gate files. Empty output is the non-weakening evidence.
git diff --stat "$base" "$head" -- <validator-source> <validator-contract-test>
```

### Suggested Approach

1. **Run the validator on the base tree.** It must fail. Record the error text that names the
   rejected record or rule.
2. **Run the same validator on an independent head tree.** It must pass. Extract the tree from
   the fetched head SHA with `git archive`. Do not run the validator against a local working
   tree, because a different local branch or a dirty tree changes the result.
3. **Diff the gate files between base and head.** Base-fail and head-pass do not prove
   non-weakening. A validator that is weakened only at head still fails at base and passes at
   head. Treat an empty diff on the validator source, its configuration, and its contract test
   as the proof. Read any gate diff line by line and reject a relaxation of the enforced rule.
4. **Confirm the repaired input is still enforced.** Check that the validator still asserts the
   same required sections, fields, or invariants, and that the repair added or fixed input
   instead of deleting the check. A repaired record that is absent from the validator's scan
   proves nothing.
5. **Run the validator contract test when the repository has one.** Record the count of passed
   tests and the exit status.
6. **Report the evidence in three parts:** the base failure, the head pass, and the gate diff.
   Do not claim non-weakening from the head pass alone, from a review comment, or from a local
   checkout that differs from the reviewed head.

### If a step is unavailable

- If the base tree cannot be materialized, report that the base-fail half is missing. Do not
  claim non-weakening.
- If the validator is addressable only through a full pipeline, run the repository's validator
  entry point on both extracted trees and record the exact command and exit status.
- If the gate diff cannot be read, report the coverage gap instead of assuming the gate is
  unchanged.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| N/A | The direct approach was successful: base tree failed, extracted head tree passed, and the gate files had no diff. | N/A | No change was necessary. |

## Results & Parameters

### Configuration

```yaml
gate_proof:
  base_tree: extract <validated-dir> from <base> with git archive into a clean directory
  head_tree: extract <validated-dir> from <fetched-head-sha> with git archive into a clean directory
  base_run: fail
  head_run: pass
  gate_diff: empty for validator source, configuration, and contract test
```

### Expected Output

- The base run fails with the validator error that names the rejected input.
- The head run exits clean on the extracted head tree.
- The diff for the validator source, configuration, and contract test is empty, or shows no
  relaxation of the rule.
- The gate contract test passes when the repository has one.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A repository with a rebase-time semantic validator over architecture records | Read-only review of a three-commit pull request | Base tree failed with a malformed-record error, the extracted head tree passed, the validator source and contract test were unchanged in the diff, and the contract test reported 9 passed. See [notes](review-prove-validator-gate-not-weakened.notes.md). |

## References

- [agents-pr-review-evidence-discipline](agents-pr-review-evidence-discipline.md) — base and
  head evidence for a remedy. This entry adds the gate-diff requirement for a validator repair.
- [derived-artifact-gate-non-vacuity](derived-artifact-gate-non-vacuity.md) — a gate over an
  empty or degraded input passes vacuously; this entry checks that the input is still enforced.
- [testing-non-vacuous-regression-guards-behavior-unchanged](testing-non-vacuous-regression-guards-behavior-unchanged.md)
  — anchors a guard on the layer that owns the decision.
- [gate-pass-with-warning-is-not-confirmation](gate-pass-with-warning-is-not-confirmation.md) —
  a pass that hides warning text is unconfirmed.
