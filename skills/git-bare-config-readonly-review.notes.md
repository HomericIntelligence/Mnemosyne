# Git Bare-Config Read-Only Review — Notes

## Capture evidence

A shared checkout in a read-only pull-request review returned `true` for
`git rev-parse --is-bare-repository` and `git config --get core.bare`, while
the source files remained in the working directory. `git status` and
`git checkout` failed with `fatal: this operation must be run in a work tree`.

The review did not change the shared repository configuration. It read the
exact reviewed head with `git show <head-oid>:<path>`, inspected the commit
range with `git diff`, and cloned the checkout with `git clone --no-hardlinks`
into a scratch directory. The clone checked out the exact head object ID and
ran the focused tests and tool checks. The shared checkout was not modified.

## Verification

- The diagnostic confirmed `is-bare-repository=true` and `core.bare=true`
  before file inspection.
- Exact-head file reads and commit inspection succeeded through the object
  database.
- The isolated clone's `HEAD` matched the reviewed head object ID.
- Focused tests and lint and type checks ran in the clone. The shared checkout
  stayed unchanged.
- The scratch clone was removed after verification.

## Privacy note

This note keeps the rule and the verification shape. It omits repository names,
local paths, issue and pull-request identifiers, and account names.
