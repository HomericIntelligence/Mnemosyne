---
name: testing-stale-assertions-after-config-channel-migration
description: "Triage tests that fail after a refactor moved a setting from an ambient channel (environment variable, module global, hook function) to a typed argument or injected seam. Use when several tests in a nightly or default-branch run fail with a missing environment key, an unexpected `None` that is now an explicit value, or a monkeypatch of a hook that no code calls, and you must choose between updating the test, repointing its patch, and deleting it."
category: testing
date: 2026-12-14
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - stale-assertion
  - config-migration
  - typed-arguments
  - environment-variable
  - monkeypatch
  - nightly-triage
  - update-or-delete
---

# Testing Stale Assertions After a Config-Channel Migration

## Overview

A refactor that passes a setting as an argument instead of reading it from the
environment, a global, or a patched hook leaves tests that still assert the old
channel. These tests fail deterministically at the refactor commit. Each one
needs a decision: update, repoint, or delete. Decide from the production call
site, not from the failure text.

## When to Use

- A nightly or default-branch run shows a cluster of failures in files that
  the refactor touched only in source.
- A failure reads `KeyError` on an environment name, `assert {...} == {...}`
  where the actual side now holds an explicit value, or a TLS or connection
  error from a patched hook that production code no longer calls.
- A later run on the current default branch passes some of the same tests,
  because other work landed after the failing run.

## Verified Workflow

### Quick Reference

```bash
# 1. Re-test on the current default branch; keep only tests that still fail.
git fetch origin <default> && git switch -c triage origin/<default>
# 2. Find the seam production uses now.
git log -S'<old channel name>' --oneline -- src/
grep -rn '<new argument name>' src/
```

### Suggested Approach

1. Re-run the failing node ids on the current default branch. Drop each test
   that passes there. Other work already fixed it, so do not edit it.
2. For each remaining failure, open the production call site that the refactor
   changed. Name the new seam: the argument, the injected object, or the
   function that now builds the object.
3. Classify each assertion:
   - **Asserts the old channel** (reads an environment key that no code sets
     now): remove that assertion. Keep the behavior assertion beside it.
   - **Patches a hook that nothing calls**: patch the function production now
     calls, with the same signature. Do not patch a wider object to make the
     error go away.
   - **Expects a value that is now explicit** (`None` became the forward
     loopback): confirm the new value at the call site and state it by the
     production constant. Do not copy the observed value into the test
     without reading the code that produces it.
4. Delete the test only when no behavior assertion remains after step 3, or
   when it only pins a constant. Update tests that prove a real contract.
5. Update generated registries that list the removed reads, such as an
   environment-surface allowlist, in the same commit. The pre-commit hook
   reports stale rows.
6. Run the changed files and the linter on a compute node, then record the
   command, the source, and the result on the pull request.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | --------------- |
| Treat every red test as a source regression | Planned a fix for each failure in the nightly run | Most failures were already fixed on the default branch | Re-test on the current default branch first |
| Match the observed value | Copied the new actual value into the expected side | It hides a wrong seam | Read the call site and use the production constant |
| Keep the registry row | Left the allowlist row of a removed read | The commit hook rejected the commit | Update the registry in the same commit |

## Results & Parameters

A review that reads only the diff can confirm that each changed assertion
still exercises the new seam and that the registry matches the tree. One gap
can remain: a repointed patch that ignores an argument no longer proves that
argument is forwarded. Name that gap in the pull request.

## Verified On

One refactor that moved a connection CA bundle and dial host from environment
variables to typed arguments. Four tests across three files were updated. The
changed files passed locally.

## References

- [testing-removed-exclusion-stale-concurrency-test](testing-removed-exclusion-stale-concurrency-test.md):
  the same triage for a removed lock primitive.
- [ci-failure-triage-and-diagnosis](ci-failure-triage-and-diagnosis.md):
  how to read the failing run and test ancestry.
