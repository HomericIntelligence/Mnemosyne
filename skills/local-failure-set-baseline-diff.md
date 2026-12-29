---
name: local-failure-set-baseline-diff
description: "Prove that a change adds no test failures when the local host cannot run the suite green. Use when the local run reports failures or errors that predate the change, when you need pre-push change-neutral evidence, when the change replaces or removes tests, or when concurrent test sessions could pollute the baseline comparison."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - testing
  - pytest
  - baseline
  - failure-set
  - triage
  - flake
  - git-worktree
  - pre-push
---

# Local Failure Set Baseline Diff

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Show which test failures a change owns, before you push, when the local host cannot run the suite green. |
| **Outcome** | Successful. One session compared a head failure set with a base failure set, classified every delta, and pushed with zero unexplained failures. CI on the head passed. |

A development host can fail tests for reasons that have nothing to do with the change: missing
filesystem semantics, fixture permission checks, host records. The suite does not go green locally.
A single "failures: N" line cannot show whether the change owns any failure. Compare the whole
failure set at the change head with the whole failure set at the base revision, then classify
every difference.

## When to Use

- The local run reports many failures or errors, and some of them exist on the unmodified base.
- You need evidence before a push that the change adds no failures. CI is the final arbiter, but
  you want to avoid a red push cycle.
- The change inverts, replaces, or removes tests, so the failure count moves in both directions.
- The failure set is too large for per-test baseline reproduction.

## Verified Workflow

### Quick Reference

```bash
# 1. Capture the head failure list: full test IDs, no truncated view
<venv>/bin/python -m pytest <affected files> -q --tb=no -rf > head_run.txt 2>&1

# 2. Baseline worktree at the base revision, with its own synced environment
git worktree add --detach <scratch-path> <base-revision>
# Sync the environment inside the scratch worktree. Do not borrow a sibling interpreter.

# 3. Run the same files with the same command in the scratch worktree -> base_run.txt

# 4. Normalize both runs to sorted ID sets, then diff
grep -E '^(FAILED|ERROR)' head_run.txt | sed 's/ - .*//' | sort -u > head_ids.txt
grep -E '^(FAILED|ERROR)' base_run.txt | sed 's/ - .*//' | sort -u > base_ids.txt
comm -23 base_ids.txt head_ids.txt   # new failures: head only; investigate each one
comm -13 base_ids.txt head_ids.txt   # resolved: base only; map to intended test changes
```

### Suggested Approach

1. **Bind every run to its own source tree.** Give the baseline worktree its own synced
   environment. A borrowed interpreter runs the wrong tree, and the comparison then proves
   nothing. See
   [borrowed-python-env-runs-wrong-worktree](borrowed-python-env-runs-wrong-worktree.md).
2. **Capture the full failure list on the first run.** Save every FAILED and ERROR line with the
   full test ID to a file. Do not pipe the run through a pager or `tail`; a truncated view loses
   IDs and forces a repeat run.
3. **Compare ID sets, not counts.** A change that replaces tests moves counts in both directions.
   A lower head count does not prove neutrality; a higher one does not prove a regression.
4. **Classify every new failure** (in head, absent in base):
   - It matches a known environment error signature on this host: environment-caused. Record the
     signature.
   - It is timing- or process-dependent, or it is flaky at base: rerun it alone with no other
     test session running. It passes: flake. It fails: a real failure; investigate it.
   - It touches a surface the change modified: a regression. Fix it before the push.
5. **Classify every resolved failure** (in base, absent in head). Each resolved ID must map to an
   intended test change: a replaced test, a removed test, or an inverted expectation. An
   unexplained resolved ID means the change hid a test that should still run.
6. **Do not run the two sessions at the same time.** Concurrent pytest sessions on one host
   starve timing-sensitive tests. They flake, and a flake looks like a new failure. Run the
   sessions sequentially. If they overlap, confirm every suspect with a solo rerun.
7. **Let CI decide.** This comparison is pre-push evidence. CI on the exact head is the final
   authority.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Pipe the run through `tail` to keep the output small | Printed only the last lines of the head run | The failure list was lost; the diff needs stable full IDs; a second run was needed | Capture the full list to a file from the first run |
| Run the head session and the baseline session together | Both suites shared one host | A timing-sensitive test failed in both concurrent runs and passed in a solo rerun; contention created a false new failure | Run the comparison sessions sequentially; confirm a suspect flake alone |
| Judge neutrality by failure counts | The head reported fewer failures than the base | Counts move when tests are replaced; only the ID set shows which failures each side owns | Compare ID sets and classify every delta |

## Results & Parameters

### Configuration

```bash
# Capture: full IDs, no traceback noise
python -m pytest <files> -q --tb=no -rf > <run>.txt 2>&1

# Normalize and compare
grep -E '^(FAILED|ERROR)' <run>.txt | sed 's/ - .*//' | sort -u > <ids>.txt
comm -23 <base_ids> <head_ids>   # new failures: investigate each one
comm -13 <base_ids> <head_ids>   # resolved: map to intended changes
```

### Expected Output

- A classified report: head revision, base revision, set sizes, and one classification per delta
  (environment, flake, regression; replaced test).
- Zero unclassified new failures before the push.

## Verified On

| Project | Context | Details |
| --------- | ---------------- | --------------- |
| A Python service repository | One session, one worktree pair, pre-push check | Head: 149 failed + 242 errors. Base: 153 failed + 246 errors. Two new failures: one matched a known host permission-error signature; one timing test passed in a solo rerun. Six resolved failures mapped to a replaced test and reverse-direction flakes. CI on the head passed. See [notes](../skills/local-failure-set-baseline-diff.notes.md). |

## References

- [borrowed-python-env-runs-wrong-worktree](borrowed-python-env-runs-wrong-worktree.md) — environment-correctness prerequisite: bind every run to its own tree.
- [ci-transient-flake-and-environment-failures](ci-transient-flake-and-environment-failures.md) — CI-side flake and host-state diagnosis.
- [ci-failure-triage-and-diagnosis](ci-failure-triage-and-diagnosis.md) — CI run-log forensics.