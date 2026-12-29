---
name: named-test-scenario-evidence
description: "Resolve a named test scenario to current pytest node IDs and report exact execution evidence. Use when a validation request names a behavior or direction instead of a test node ID, an aggregate quiet test run hides which test passed, or a reviewer asks for an explicit result for one scenario."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [pytest, test-selection, node-id, evidence, validation, reporting]
---

# Named Test Scenario Evidence

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-29 |
| **Objective** | Give exact execution evidence for a named test scenario when the request does not name its pytest node. |
| **Outcome** | Operational. An aggregate file-level run can pass while still hiding which test implements the named scenario. Resolving the scenario to a current node ID and running that node separately provides the missing evidence. |

## When to Use

- A validation request names a behavior, direction, or branch but gives no test node ID.
- An aggregate quiet test run passes, but its count does not identify the named scenario.
- A literal search for the scenario phrase finds no test because the test name or docstring paraphrases the behavior.
- A reviewer asks for an explicit result for one scenario in addition to the requested aggregate command.
- A request forbids a known failing check, a full profile, or a broader validation claim.

## Verified Workflow

### Quick Reference

```bash
# Find candidate tests from the scenario meaning, not only the literal phrase.
grep -RIn -E "<semantic-term-1>|<semantic-term-2>" <test-root>

# Read each candidate definition, docstring, and parameter ID. Then verify the
# current node ID before running it.
pytest --collect-only -q <test-file>

# Run the requested aggregate command unchanged, then run the exact scenario.
<aggregate-test-command>
pytest <test-file>::<test-name> -q
```

### Suggested Approach

1. Write the scenario contract first: the named behavior, expected branch or direction, constraints, forbidden checks, and required report fields.
2. Search the current test source for semantic terms. Read candidate definitions, docstrings, and parameter IDs. Do not require the request phrase to appear literally.
3. Resolve the scenario to one or more exact node IDs from the current tree. Include a parameter case when the scenario names one branch of a parametrized test. Do not reuse an ID from cache, an old report, or a similar name.
4. Run the aggregate command exactly as requested. Then run the exact node command separately. Record each command, exit status, summary, and relevant warning.
5. If the scenario maps to multiple nodes, report each node result or state the exact combined selection. Do not infer the named scenario from the aggregate count.
6. Record checks that the request excludes. A pass in the requested checks is not full-scope, profile, or merge validation.
7. If the scenario does not resolve to a current node, report the resolution gap. Do not run a guessed node and call it the named scenario.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Search for the exact scenario phrase | Searched the test source for the literal words used in the request. | The test paraphrased the same behavior in its name and docstring, so the literal search found no match. | Search semantic terms, then read candidate definitions and docstrings before selecting a node. |
| Rely on the aggregate run | Ran only the requested file-level quiet command. | Its pass count did not show which test implemented the named scenario. | Run the resolved exact node separately and report its command, exit status, and summary. |

## Results & Parameters

### Configuration

```text
scenario: <named behavior or direction>
constraints: <forbidden checks and scope limits>
node IDs: <test-file>::<test-name>[<parameter>]
aggregate: <exact aggregate command> -> <exit status> <summary>
target: <exact node command> -> <exit status> <summary>
warnings: <relevant warning text or none>
excluded: <check names that were not run>
```

### Expected Output

- The aggregate command result remains exact and unchanged.
- Each named scenario has an exact current node ID, command, exit status, and summary.
- Excluded checks are named and are not reported as passed or failed.
- The report states the validation scope and does not claim more than the executed checks support.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Unnamed repository validation task | Read-only current-state test task with a named scenario and an aggregate test command | The scenario resolved to a current node after semantic search. The aggregate command and exact node command both passed. |

## References

- [Derive pytest node IDs from the current tree](pytest-cache-nodeids-derive-from-source.md)
- [Pytest configuration, discovery, and CI pitfalls](pytest-configuration-discovery-and-ci-pitfalls.md)
