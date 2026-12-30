---
name: git-bare-config-readonly-review
license: BSD-3-Clause
description: "Inspect and test a reviewed commit when a local checkout reports core.bare=true although a working tree exists. Use when git work-tree commands fail with 'this operation must be run in a work tree' and the review must remain read-only."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - git
  - bare-repository
  - read-only-review
  - exact-head
  - isolated-clone
  - core-bare
---

# Git Bare-Config Read-Only Review

## Overview

| Field | Value |
| ------- | ----------- |
| **Date** | 2026-12-30 |
| **Objective** | Review and test an exact commit without changing a checkout whose Git configuration reports `core.bare=true` while a working tree exists. |
| **Outcome** | Operational. The shared checkout refused work-tree commands and reported `is-bare-repository=true` although source files were present. Exact-head inspection through `git show` and tests in an isolated clone succeeded without a configuration change. |

## When to Use

- `git status`, `git checkout`, or `git rev-parse --show-toplevel` fail with `fatal: this operation must be run in a work tree`, but the project files and a `.git` directory exist.
- `git rev-parse --is-bare-repository` and `git config --get core.bare` both report `true` for the checkout.
- You must inspect or test an exact pull-request head and the task must not modify the shared checkout.
- A read-only test run needs real source files, but the shared checkout cannot check out the head.

## Verified Workflow

### Quick Reference

```bash
# Diagnose without changing configuration.
git -C <checkout> rev-parse --is-bare-repository   # true
git -C <checkout> config --get core.bare           # true
git -C <checkout> rev-parse --show-toplevel        # fatal: this operation must be run in a work tree

# Read exact-head files without a work tree.
git -C <checkout> show <head-oid>:<path/to/file>

# Run tests on the exact head in an isolated clone.
git clone --no-hardlinks --quiet <checkout> <scratch-clone>
git -C <scratch-clone> checkout --quiet <head-oid>
git -C <scratch-clone> rev-parse HEAD
```

### Suggested Approach

1. Confirm the state. Run the three diagnostic commands above. A bare-configured repository can still contain project files beside `.git`; do not treat the missing work-tree status as missing source.
2. Do not change `core.bare` or `core.worktree` during a read-only review. That change mutates shared repository configuration and can alter how other sessions read the checkout. Keep the configuration unchanged unless repair is explicitly in scope and authorized.
3. Read the reviewed instance from the object database. Use `git show <head-oid>:<path>` for changed files and `git diff <base-oid>...<head-oid>` or `git show <head-oid>` for commit evidence. These commands work without a work tree.
4. Run tests and tools in an isolated clone. Clone the local checkout with `--no-hardlinks`, check out the exact head object ID, and confirm `git rev-parse HEAD` equals the head. Run the focused tests, lint, and type checks there. Do not run a build from the shared directory because its on-disk files are not bound to the head.
5. Record the evidence boundary. File inspection can use the shared object database. Test results apply to the isolated clone at the exact head. Report the clone cleanup result after the run.
6. If the configuration change is part of an authorized implementation task, not a read-only review, first confirm the shared tree has no foreign changes, then repair or use an isolated worktree as the task requires. Do not infer authorization from a review request.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | ------------- |
| Run `git status` and `git checkout` in the shared checkout | Tried to fetch and check out the reviewed head in place | Git rejected the work-tree command because the repository reported `core.bare=true` | Diagnose the configuration before assuming the checkout has no relevant files. Use `git show` or an isolated clone. |
| Change `core.bare` to get a work tree | Considered setting `core.bare=false` on the shared checkout | A read-only review must not mutate shared repository configuration; other sessions can depend on the current state | Keep the shared configuration unchanged. Clone into a scratch directory for tests. |
| Test from unchanged files in the shared checkout | Tried to use the existing source tree for the tests | The on-disk files are not bound to the reviewed commit, and Git cannot check them out | Clone the checkout, check out the exact head object ID, and confirm `HEAD` before tests. |

## Results & Parameters

### Configuration

```yaml
diagnosis:
  git_status: "fatal: this operation must be run in a work tree"
  is_bare_repository: true
  core_bare: true
  files_present: true
read_only_paths:
  inspect: "git show <head-oid>:<path>"
  diff: "git diff <base-oid>...<head-oid>"
  test: "clone --no-hardlinks, checkout <head-oid>, verify HEAD"
forbidden_without_authorization:
  - "git config core.bare false"
  - "git config core.worktree ..."
  - "checkout or reset in the shared checkout"
```

### Expected Output

- The diagnostic commands identify `core.bare=true` while the source files remain present.
- The exact reviewed files render through `git show`.
- The isolated clone has `HEAD` equal to the reviewed head object ID.
- Focused tests run in the clone without a change to the shared configuration.
- The shared checkout stays at its original state.

## Verified On

| Project | Context | Details |
| ------- | --------- | --------- |
| Internal repository (identifier withheld) | Read-only pull-request review | The shared checkout reported `is-bare-repository=true` and refused work-tree commands. `git show` and an isolated clone at the exact head worked without a configuration change. See [notes](git-bare-config-readonly-review.notes.md). |

## References

- [Git repository layout](https://git-scm.com/docs/gitrepository-layout)
- [git show](https://git-scm.com/docs/git-show)
- [git clone](https://git-scm.com/docs/git-clone)
- [pr-review-two-dot-vs-three-dot-diff](pr-review-two-dot-vs-three-dot-diff.md)
