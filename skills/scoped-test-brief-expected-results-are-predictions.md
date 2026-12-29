---
name: scoped-test-brief-expected-results-are-predictions
description: "Report scoped test-run results as facts, not as the brief's predicted pattern. Use when a delegated or sub-agent task names exact test node IDs and states which ones should fail or pass, such as a TDD RED check or a characterization check; when a run result deviates from the stated pattern; when parametrized tests expand to more nodes than the brief names; or when the command's named interpreter cannot start the test suite."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - testing
  - pytest
  - sub-agent
  - tdd
  - red-test
  - characterization
  - reporting
  - git-worktree
---

# Scoped Test Briefs: Expected Results Are Predictions, Not Verdicts

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Report a scoped test run truthfully when the task brief predicts which tests should pass or fail. |
| **Outcome** | Successful. One delegated read-only RED verification run returned 6 failures and 4 passes against a prediction of 5 and 5. Both deviations were reported with code-level mechanism evidence, and the four matching passes were reported as passes. |

A test brief can name an exact command and describe the expected outcome:
"these tests fail, these pass." In a TDD RED run the production code is
intentionally unchanged, so the prediction usually comes from a design
document or a prior reasoning pass. The prediction is evidence about intent,
not a verdict about the run. A truthful report has three parts: the exact
expanded selection, the per-node result, and a mechanism for every node that
deviates from the prediction.

Two failure modes matter:

- **False conformance.** The report omits, reclassifies, or explains away a
  deviating case so the result appears to match the prediction. This destroys
  the value of the check, because the deviation is usually the new information.
- **Unverified deviation.** The report calls every deviating case a mismatch
  with the predicted pattern without checking whether an environment artifact
  produced it. The reader cannot tell a behavior gap from a broken runner.

## When to Use

- A task brief names exact test node IDs and states which should fail or pass,
  such as a TDD RED verification or a characterization confirmation.
- You are a delegated or sub-agent runner whose report will drive a later
  decision (fix the code, adjust the test, or accept the design).
- Parametrized tests expand to more collected nodes than the brief names.
- The command's named interpreter cannot start the suite, for example it has
  no test runner or an incomplete plugin set.

## Verified Workflow

### Quick Reference

```text
1. Bind the environment to the tree under test before the run:
   <runner-python> -c "import <package>; print(<package>.__file__)"
   The path must be inside the worktree under test. See
   [borrowed-python-env-runs-wrong-worktree](borrowed-python-env-runs-wrong-worktree.md).
2. Run the named node list exactly as given.
3. Report: expanded selection count, pass/fail node IDs, exit code.
4. For each node that deviates from the predicted pattern, classify the
   mechanism before you write the report.
5. Disclose every substitution: a different interpreter, a PYTHONPATH binding,
   or any deviation from the literal command.
```

### Suggested Approach

1. **Expand the selection first.** Parametrized nodes count as separate
   selections. A brief that names 7 node IDs can select 10 items. Report the
   collected count and the full node ID list, not the brief's list.
2. **Compare result to prediction per node, not per group.** Each node gets
   one of three report facts: matches, deviates-with-mechanism, or
   deviates-unclassified. Never leave a deviation unclassified silently.
3. **Classify each deviating case:**
   - **Environment artifact.** The failure comes from the runner, an
     interpreter binding, a plugin, or a host condition. Prove it with the
     import check and, where the claim looks environmental, compare the code
     path with the base or main checkout to show both trees hold the same code
     and the failure is not environment-derived.
   - **Code mechanism.** The current code produces this result by its own
     logic. Read the failing path read-only and name the code location and the
     behavior that causes it. Do not fix the code; in a RED run the change is
     the next step, owned by someone else.
   - **Test or fixture data.** The prediction assumed different fixture data,
     context facts, or notes emission. Name the field that differs, for
     example an extra warning note emitted for a different model than the
     record under test.
4. **Keep the deviating case visible even when its cause is outside the
   predicted intent.** A case that fails for a fixture reason still deviates
   from the prediction, and the reader must decide whether the prediction or
   the fixture is wrong. State which assertion line failed and what the
   comparison showed.
5. **Disclose substitutions.** If the named interpreter lacks the test runner,
   resolve the project's test environment (project docs, an existing virtual
   environment, or the lockfile runner) and say exactly what you ran instead.
   Keep the substitution minimal: same node list, same working directory.
6. **Do not edit anything.** A scoped run brief is usually read-only. No fix,
   no test edit, no stage or commit.

### If a Deviation Contradicts the Brief's Stated Intent

Report it in a separate section: "discrepancies with the predicted pattern."
For each one, give the failed assertion, the observed value, the expected
value, and the mechanism class. Do not merge the deviation into the matching
cases, and do not soften the label. The coordinator may still act on the
prediction; the report's job is to make the gap decidable.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Run the brief's literal command with the shell default interpreter | Executed the named command with the default `python3` | The default interpreter had no test runner, and the first candidate interpreter failed plugin import on a missing dependency | Resolve the project's test environment before reporting a run failure, and disclose the substitution |
| Report the whole selection as "RED as predicted" without per-node checks | Considered before writing the report | Two of the four predicted-pass nodes failed, and two predicted-fail nodes passed after parameter expansion; a group label would have hidden both | Compare per node; expand parametrized selections; classify every deviation |

## Results & Parameters

| Item | Required value |
| --- | --- |
| Pre-run binding | `import <package>; <package>.__file__` inside the worktree under test |
| Selection report | Expanded collected count and every node ID, including parametrized IDs |
| Deviation report | Failed assertion line, observed vs expected, mechanism class (environment, code, fixture) |
| Substitution report | Exact interpreter and binding used in place of the literal command |
| Scope bound | No source or test edits; no stage, commit, or push; no wider suite than named |

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A model-serving platform repository | One delegated read-only TDD RED verification in a task worktree | The brief predicted 5 failures and 5 passes across 7 named nodes; the run collected 10 nodes and returned 6 failures and 4 passes. Both deviation cases were classified with read-only code inspection, and the report flagged them separately. See [notes](../skills/scoped-test-brief-expected-results-are-predictions.notes.md). |

## References

- [borrowed-python-env-runs-wrong-worktree](borrowed-python-env-runs-wrong-worktree.md) — Bind the interpreter to the tree under test before any result counts.
- [local-failure-set-baseline-diff](local-failure-set-baseline-diff.md) — Classify a whole failure set against a base revision when the suite cannot run green.