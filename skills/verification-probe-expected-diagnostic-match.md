---
name: verification-probe-expected-diagnostic-match
license: BSD-3-Clause
description: "Accept a failed verification command as evidence only when its exit code and diagnostic match the expected result. Use when a planned absence check (for example, pytest collection of a deleted path that must report a missing-path usage error) instead fails earlier with a different error such as a conftest import failure, when a setup or environment fault masks the probe's intended diagnostic, or when you must decide whether a command failure proves the plan's claim."
category: testing
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - verification
  - evidence
  - probe
  - expected-diagnostic
  - absence-check
  - negative-evidence
  - pytest
  - conftest
  - environment-error
  - project-environment
  - plan-execution
---

# Verification Probe Expected Diagnostic Match

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-30 |
| **Objective** | Decide whether a failed verification probe is valid evidence for the planned claim. |
| **Outcome** | Operational. A planned absence probe first failed in a test-harness import because the project environment lacked a dependency group. After the environment repair, the probe produced the expected missing-path diagnostic. |

A verification plan states a command and its expected result. For a negative or
absence claim, the expected diagnostic is the proof. A command that fails before
it reaches the subject proves nothing about the subject: the same failure occurs
for an existing target, a missing target, and an empty path.

Treat a diagnostic mismatch as a harness fault. Repair the environment and run
the command until it emits the expected exit code and message. Record the probe
as unverified when a repair is not available.

## When to Use

- An approved plan or task contract gives a command, exit code, and diagnostic as
  evidence for a claim.
- The claim is negative or an absence check, for example: "collecting the deleted
  test path must fail with file or directory not found", "the listing must print
  no output", or "the command must exit 4".
- The first run fails earlier with a setup, import, interpreter, authentication,
  or configuration error that does not name the probe subject.
- A test-runner launcher resolves an executable outside the project environment,
  or the project environment lacks the optional dependency group that contains the
  runner.
- You are about to record "the command failed", "no tests were collected", or a
  nonzero exit code as proof that the planned condition holds.

## Verified Workflow

### Quick Reference

```text
1. Read the expected result from the plan: exit code plus a diagnostic that names the subject.
2. Run the probe and compare exit code and diagnostic text.
3. Match -> record the command, environment binding, exit code, and diagnostic.
   Mismatch from an earlier setup failure -> not evidence; repair harness and re-run.
4. Repair unavailable -> record the probe as unverified with the environment error and limit.
```

```bash
# Expected evidence: the probe reaches the subject and names it.
<project-env>/bin/python -m pytest tests/<deleted-file>.py --collect-only -q
# ERROR: file or directory not found: tests/<deleted-file>.py   (exit code 4)

# Not evidence: the command failed before it read the subject path.
# ImportError while loading conftest ... ModuleNotFoundError: No module named '<package>'

# Bind the command to the project environment before the re-run.
<project-env>/bin/python -c "import <package>; print(<package>.__file__)"
# The printed path must be inside the checkout under test.
<project-env>/bin/python -m pytest tests/<deleted-file>.py --collect-only -q
```

### Suggested Approach

1. **Write the expected signature before the run.** Extract the exit code and the
   expected diagnostic from the plan or contract. State the subject that the
   diagnostic must name: a path, a node identifier, a symbol, or a record. A
   generic failure without the subject is not a signature.
2. **Validate the signature against a control.** When the plan does not specify
   the exact message, derive it from a control run that must produce the same
   error for a different but real subject, or from the product's error format. A
   negative control that creates the forbidden artifact and makes the check report
   it also confirms that the check can fire.
3. **Compare the actual failure cause.** Read the first error frame and the exit
   code. If the failure came from loading the harness, the interpreter, the
   configuration, or a dependency, classify it as a harness fault. It does not
   confirm or refute the planned claim.
4. **Do not record the mismatch as evidence.** A nonzero exit code, an empty
   collection, or a failed import must not appear as confirmation of absence,
   removal, or a bad path.
5. **Repair the harness, then re-run.** Sync the dependency group or extra that
   contains the tool, and invoke the command through the project interpreter. For
   a package-runner fallback that selects a host executable from `PATH`, apply
   [uv-offline-validation-sync-first](uv-offline-validation-sync-first.md) and the
   runner-origin check in
   [pytest-configuration-discovery-and-ci-pitfalls](pytest-configuration-discovery-and-ci-pitfalls.md).
   Keep the probe read-only when the plan makes no source change.
6. **Require the expected diagnostic.** Repeat until the exit code and diagnostic
   match the expected signature. Record the command, the interpreter or
   environment binding, the exit code, and the diagnostic text.
7. **Declare the limit when repair is not possible.** If the environment cannot
   be repaired within authority or time, record the probe as unverified. Include
   the exact command, the environment error, and the reason it does not prove the
   planned claim. Continue independent work that does not depend on that probe.

### Plan-Time Companion Check

A plan whose acceptance evidence is a failure diagnostic needs the command
dry-run before approval. See
[plan-verification-commands-are-dry-run-before-approval](plan-verification-commands-are-dry-run-before-approval.md)
for the planning checks: non-vacuous selection, base-commit dry runs, and
negative controls. This entry applies when the plan runs and its actual result
does not match the stated expectation.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| 1 | Recorded a pytest collection failure on a deleted test path as proof that the path was absent. | The run failed in `conftest` with `ModuleNotFoundError` because the launcher selected a test runner outside the project environment. The same error occurs for an existing path. | Compare the exit code and diagnostic with the expected result. A failure before the subject is a harness fault. |
| 2 | Treated "no tests collected" or a nonzero exit code as the expected usage error. | Different causes share the same generic failure shape. The exit code alone did not identify the subject that failed. | Negative evidence needs the expected diagnostic that names the subject. |
| 3 | Recorded the environment error as unverified absence without a repair attempt. | The project environment could be completed with its development dependency group, and the probe then emitted the expected missing-path diagnostic. | Repair the harness first when the environment is fixable. Record unverified only when repair is unavailable. |

## Results & Parameters

### Configuration

```yaml
probe_expectation:
  command: <exact command from the plan>
  exit_code: <expected exit code>
  diagnostic: <message text that names the subject>
evidence_valid: exit code and diagnostic match the expectation
on_mismatch: classify as harness fault, repair environment, and re-run
on_unrepairable: record unverified with command, error, and limit
environment_binding: project interpreter and dependency group that contains the tool
```

### Expected Output

- A command output whose exit code and diagnostic name the probe subject.
- An evidence record with the command, environment binding, exit code, diagnostic,
  and the expected result it matches.
- For a mismatch: the harness fault, the repair, and the re-run that produced the
  expected diagnostic.
- For an unrepairable harness: an explicit unverified entry, not a pass and not a
  confirmed absence.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| A Python repository | Read-only closeout of an overtaken issue plan | The planned absence probe first failed in `conftest` import because the project environment lacked the dependency group with the test runner. After the group sync and invocation through the project interpreter, the probe emitted the expected missing-path usage error. No source change occurred. See [notes](verification-probe-expected-diagnostic-match.notes.md). |

## References

- [Plan verification commands are dry-run before approval](plan-verification-commands-are-dry-run-before-approval.md)
- [uv offline validation: synchronize before running](uv-offline-validation-sync-first.md)
- [Pytest configuration, discovery, and CI pitfalls](pytest-configuration-discovery-and-ci-pitfalls.md)
- [Local test environment guard divergence](local-test-env-guard-divergence.md)
- [Plan precondition unmet: stop before PR](plan-precondition-unmet-stop-before-pr.md)
- [Planning: verify issue premise before implementing](planning-verify-issue-premise-before-implementing.md)
