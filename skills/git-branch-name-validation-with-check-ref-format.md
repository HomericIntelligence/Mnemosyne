---
name: git-branch-name-validation-with-check-ref-format
license: BSD-3-Clause
description: "Validate application-supplied Git branch names against Git semantics, including the special rejection of HEAD by git check-ref-format --branch. Use when implementing or reviewing a branch-name validator, when a hand-written refname regex admits a name Git rejects, or when multiple public validators share a branch-name rule."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [git, branch-name, refname, validation, check-ref-format, HEAD, public-validator, regression, oracle]
---

# Validate Git Branch Names with Git

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Reject every application branch name that Git rejects without omitting a branch-specific rule. |
| **Outcome** | Successful. Public validators that accepted `HEAD` now reject it after comparison with `git check-ref-format --branch`. |

## When to Use

- An application validates branch names before it creates, records, or publishes work.
- A hand-written validator encodes general Git refname constraints with a regular expression or a set of component checks.
- A branch-name helper passes its tests, but a public request validator or result validator accepts a name that Git rejects.
- Tests use the invalid examples from an earlier report, but they do not compare the complete decision rule with Git.
- You must decide whether rejection of some Git-valid branch names is acceptable for a deliberately narrower contract.

Do not use this entry for branch recovery, stale-branch classification, or ancestry checks. Use `git-branch-state-triage-and-recovery` for those decisions.

## Verified Workflow

### Quick Reference

```bash
git check-ref-format --branch 'HEAD'
# Exit 128: fatal: 'HEAD' is not a valid branch name

git check-ref-format --branch 'feature/x'
# Exit 0
```

Use exit code 0 as acceptance and a nonzero exit code as rejection. Reject `HEAD` explicitly when an application validator cannot call Git.

### Suggested Approach

1. **Define the conformance direction.** An application that creates or records a Git branch must not accept a name that Git rejects. If the application accepts only a documented subset of Git-valid names, that narrower behavior can be safe. Confirm the contract before you call rejected unusual names a defect.
2. **Use the real Git command as the oracle where possible.** `git check-ref-format --branch <name>` applies the branch-name rule. Pass the name as an argument-vector element, not through shell interpolation. If the application cannot call Git at runtime, use the command in tests and mirror its rules in the implementation.
3. **Include branch-specific rules in a hand-written validator.** General refname rules alone do not show the special `HEAD` rejection in the `--branch` form. Reject `HEAD` explicitly and keep the required component, character, length, and pattern constraints.
4. **Exercise every public validation entry point.** Test the command, result, request, and other public boundaries that accept a branch field. A test of only the internal helper does not prove that a caller rejects the value.
5. **Create an oracle-driven probe matrix.** Include `HEAD`, leading slash, trailing slash or dot, empty components, dot-leading components, `.lock` components, `..`, `@{`, backslash, control characters, spaces, and invalid characters. Include ordinary valid names such as `main`, `feature/x`, and `v1.2.3`. Compare the application decision with the Git exit status.
6. **Classify each difference.** An application acceptance where Git rejects is a defect. An application rejection where Git accepts is a deliberate narrower contract only when the requirement permits it and the contract documents it. Do not hide either class.
7. **Lock the repair through public behavior.** Add a negative case for `HEAD` and for each distinct rule. Confirm that removal of the `HEAD` guard makes the public regression fail, then rerun the oracle probes after the repair.

The observed evidence and probe shapes are in
[`git-branch-name-validation-with-check-ref-format.notes.md`](git-branch-name-validation-with-check-ref-format.notes.md).

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Hand-written validator from general refname rules | Encoded leading-slash, component, dot, `.lock`, `..`, `@{`, and backslash constraints in an application regex. | General refname rules omitted the branch-specific rejection of `HEAD`; public validators accepted it while `git check-ref-format --branch HEAD` exited 128. | Compare the validator with the actual branch check command and explicitly reject `HEAD` in a hand-written implementation. |
| Tests limited to reported invalid examples | Added cases for the slash, dot-component, empty-component, and `.lock` defects that an earlier review reported. | Those examples exercised only the listed constraints. They remained green while `HEAD` was admitted. | Use an authoritative oracle matrix with one negative case for each distinct constraint, including branch-specific rules. |

## Results & Parameters

### Configuration

```yaml
branch_validation:
  oracle_command: ["git", "check-ref-format", "--branch", "<name>"]
  accept_exit_code: 0
  reject_exit_codes: nonzero
  branch_specific_rejection: ["HEAD"]
  public_validators:
    - command_or_request
    - result_or_response
  difference_policy:
    application_accepts_git_rejects: defect
    application_rejects_git_accepts: documented_conservative_narrowing
```

### Expected Output

- `HEAD` fails validation in every public entry point and `git check-ref-format --branch HEAD` exits 128.
- Every probed name that the application accepts also exits 0 through Git.
- A Git-valid name rejected by the application appears in a documented narrower contract, or it is a defect when full Git acceptance is required.
- Removing the `HEAD` rejection or another distinct constraint makes its public regression case fail.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A project with a hand-written branch-name validator (generalized) | Independent implementation re-review and repair verification | Public command and result validators admitted `HEAD`; Git rejected it. An explicit `HEAD` guard and public regression cases passed the focused suite and independent oracle probes. See [notes](git-branch-name-validation-with-check-ref-format.notes.md). |

## References

- [git check-ref-format documentation](https://git-scm.com/docs/git-check-ref-format)
- [Git branch state triage and recovery](git-branch-state-triage-and-recovery.md) — different boundary: existing branch state and ancestry, not branch-name syntax.
- [Non-vacuous regression guards](testing-non-vacuous-regression-guards-behavior-unchanged.md) — name the mutation that each regression guard must catch.
