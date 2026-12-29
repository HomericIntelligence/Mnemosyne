---
name: pytest-repeated-k-filter-last-wins
description: "Detect and correct a filtered pytest command that repeats the -k option and silently keeps only the last filter for all test paths. Use when a verification command gives one -k per test file, when a keyword-filtered run passes with fewer tests than expected, or before you cite a keyword-filtered pytest pass as evidence."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [pytest, keyword-filter, repeated-option, last-wins, test-selection, verification-evidence, false-pass, cli]
---

# Pytest Repeated -k Filter Last Wins

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Prevent a verification command from losing test coverage when it repeats the pytest `-k` option. |
| **Outcome** | Successful. A local probe showed that a command with two `-k` options applies only the last filter to every test path; one combined expression selects all intended nodes. |

Pytest accepts a repeated `-k` option without an error and keeps only the last value. The last
expression applies to all test paths in the command. A non-empty selection, a passing result, and a
zero exit code cannot show that an earlier filter ran.

## When to Use

- A verification command gives more than one `-k` option, for example one filter per test file in a multi-file command.
- A filtered pytest run passes with fewer tests or nodes than the command appears to request.
- You write a plan, review, or task command that filters several test paths with keywords.
- You will cite a keyword-filtered pytest pass as evidence for a change or a review claim.
- A `--collect-only` result is non-empty, and you must confirm that each intended node family is selected.

## Verified Workflow

### Quick Reference

```bash
# Wrong: only the last -k (gamma) applies to both test paths.
python -m pytest -q test_a.py -k alpha test_b.py -k gamma

# Fix A: one combined expression covers all intended node families.
python -m pytest -q test_a.py test_b.py -k "alpha or gamma"

# Fix B: one pytest invocation per filter.
python -m pytest -q test_a.py -k alpha
python -m pytest -q test_b.py -k gamma

# Prove the collected node set for the exact command.
python -m pytest --collect-only -q test_a.py test_b.py -k "alpha or gamma"
```

### Suggested Approach

1. **Count the `-k` options in the command.** When the command contains more than one `-k`, only
   the last expression is active. The expressions before it are dead text. Do not assume that a
   `-k` after a test path applies only to that path.
2. **Correct the command before you run it.** Pass one `-k` expression that covers every intended
   node family. Use `or` between the node tokens. When the filters must stay separate, use separate
   pytest invocations. Do not pass one `-k` per test file in one invocation.
3. **Prove the selected node set for the exact command.** Add `--collect-only -q` and read the node
   IDs. Confirm that the list contains each intended file and node family. A non-empty list and exit
   code 0 prove only that the last filter matched something.
4. **Treat a pass count from a multi-`-k` command as unverified.** Do not report the count as
   evidence until the collected node IDs match the claim. If the command cannot be changed, report
   the exact node IDs that ran and the nodes that the command missed.
5. **Apply the rule when you review commands.** A command that repeats `-k` can pass and still
   leave the main behavior under test unselected. Correct the command in the plan, review brief, or
   final report.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| One `-k` per test file in one command | Ran `pytest test_a.py -k alpha test_b.py -k gamma` | Pytest kept one value for `-k`. It applied `gamma` to both paths, selected only `test_b.py::test_gamma`, and deselected three tests with exit code 0 | Use one combined expression or separate invocations |
| Trust a non-empty pass as proof that each filter ran | A multi-file command with two `-k` options exited 0 with tests selected | The last filter alone selected a test. The count and the exit code looked correct, while the earlier filter had no effect | Compare the collected node IDs with each intended node family |
| Expect a repeated option to fail or combine | Passed `-k` twice and expected a usage error or two active filters | Pytest accepted the duplicate option without a warning and silently kept the last value | Check the option semantics and the collected node set before you trust the filter |

## Results & Parameters

### Configuration

```text
Repeated -k option:       only the last expression is used, for every test path
Correct command forms:    one combined -k expression, or one invocation per filter
Selection proof:          exact command with --collect-only -q, then read the node IDs
Evidence acceptance rule: collected node IDs match each intended file and node family
```

### Expected Output

- The corrected command collects and runs each intended test node.
- The collected node list contains one entry for each intended node or node family.
- A reported result names the exact collected node IDs, not only a pass count.
- For the probe command, `--collect-only -q` lists `test_b.py::test_gamma` only for the repeated
  `-k` form and lists every intended node for the combined form.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A Python project that uses pytest | Local probe with two test files and four tests | The repeated `-k` command collected one node and reported `1 passed, 3 deselected`; the combined expression reported `2 passed, 2 deselected`. See [notes](../skills/pytest-repeated-k-filter-last-wins.notes.md). |
| A Python project that uses pytest | Review verification slice with a multi-file command that repeated `-k` | The slice reported 11 passed and the collected nodes spanned both files because the last filter token also matched the first file's intended nodes. The first filter was dead text. See [notes](../skills/pytest-repeated-k-filter-last-wins.notes.md). |

## References

- [Pytest: Specifying which tests to run](https://docs.pytest.org/en/stable/how-to/usage.html#specifying-which-tests-to-run)
- [Verification gate: zero-test false pass](testing-verification-gate-zero-test-false-pass.md) — zero-selection triage; here the selection is non-empty but is filtered by the wrong expression.
- [Plan verification commands are dry-run before approval](plan-verification-commands-are-dry-run-before-approval.md) — prove a selection is non-empty; this entry adds that a non-empty selection can still omit intended nodes.
- [Argparse repeated multi-value options overwrite earlier values](argparse-repeated-multivalue-flag-overwrites.md) — the same last-occurrence mechanism in an application CLI parser.
