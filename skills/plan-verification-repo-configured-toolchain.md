---
name: plan-verification-repo-configured-toolchain
description: "Run the repository's configured interpreter and checker when an approved plan's verification command names a tool or interpreter the repository does not configure. Use when: (1) a plan command fails with a missing module or a missing tool before it checks the change, (2) the repository configures a different checker or a project environment for the same invariant, or (3) an ambient copy of the plan-named tool reports many errors in files the change did not touch."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - plan-verification
  - verification-command
  - repo-toolchain
  - configured-checker
  - interpreter
  - project-environment
  - missing-module
  - unconfigured-tool
  - substitution-disclosure
  - pre-commit
  - type-checker
  - approved-plan
---

# Plan Verification Uses the Repository's Configured Toolchain

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-30 |
| **Objective** | Give an approved plan's verification criterion valid evidence when the plan's literal command names a tool or interpreter the repository does not configure. |
| **Outcome** | Operational. The plan's test command failed on the bare interpreter with a missing package, the project environment passed the focused tests, the plan's named type checker was absent and unconfigured, and the repository's configured type-check hook passed the touched module. The delivery record stated the substitution and the reason. |

## When to Use

- You execute an approved plan's verification command and it fails before it checks the change: `No module named <package>` under the bare interpreter, or the named tool is absent from the project environment.
- The repository configures a different checker for the same invariant than the plan names, for example a type-check or lint hook in its pre-commit configuration or CI workflow.
- An ambient copy of the plan-named tool exists on `PATH`, and its unconfigured run reports many errors in files you did not touch.
- The plan review could not run the commands (for example, a read-only planning stage), so the implementer is the first to execute them.

## Verified Workflow

### Quick Reference

```bash
# 1. Read the repository configuration for the invariant; the plan text is not the tool authority.
grep -nE '(id|name|entry):' .pre-commit-config.yaml
grep -nE 'name:|run:|uses:' .github/workflows/*.yml
grep -nE '^\[tool\.|testpaths|pythonpath' pyproject.toml
grep -niE 'pytest|uv run|\.venv|virtual environment' CONTRIBUTING.md README.md

# 2. Run the tests through the project's configured interpreter or runner wrapper.
.venv/bin/python -m pytest <test-path>::<test-name> -q
# or the documented wrapper, for example:
uv run --locked <tool> <args>

# 3. Run the repository-configured checker for the named invariant.
<configured hook entry from .pre-commit-config.yaml or the CI workflow>

# 4. Disclose the substitution in the delivery record.
#    plan command -> failure -> configured substitute -> reason
```

### Suggested Approach

1. **Name the invariant before you replace the command.** Read the criterion, for example "tests for the changed behavior" or "lint and types for the touched module". The invariant is the evidence the criterion requires; the plan's command is one attempt to produce it.
2. **Resolve the repository's tool authority first.** Read the pre-commit configuration, the CI workflow jobs, the project manifest, and the contributor guide. The configuration that runs in CI is the authority for the tool name, its entry point, and its environment. A command that exists only in the plan is not repository configuration.
3. **Select the configured interpreter or runner.** When the package uses a source layout or the tests import the project package, the bare interpreter cannot import it. Use the project virtual environment or the repository's documented runner wrapper. Treat `No module named <package>` from the bare interpreter as an environment selection error, not a code failure.
4. **Map the invariant to the configured checker.** When the repository configures its type check through a different tool than the plan names, run that configured hook entry for the same invariant. A criterion that names types stays required; its tool is the repository's type checker, not the plan's tool name.
5. **Do not use an ambient unconfigured tool as evidence.** A globally installed copy of the plan-named tool loads no repository configuration or project dependencies. Its output includes pre-existing errors in unrelated files. Do not report those errors as failure of the change, and do not edit those files. Confirm that the tool is configured in the repository before you read its output as evidence.
6. **Do not skip or widen the criterion.** Do not install a tool the repository does not configure only to satisfy plan text, and do not weaken the check. When the repository has no configured equivalent for the invariant, record the gap and report the exact command that is unavailable.
7. **Disclose the substitution.** In the delivery record and the pull-request body, write the plan's original command, its failure output, the repository-configured substitute command, and the reason. A substitute is evidence about the named invariant; it is not a pass for the command that did not run.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Attempt 1 | Ran the plan's test command with the bare system interpreter | The command failed with `No module named <package>` before it collected a test because the package is importable only in the project environment | Resolve the project interpreter or runner wrapper before you treat an import error as a code failure |
| Attempt 2 | Ran the plan-named type checker with the project interpreter | The project environment does not contain that tool, and the repository configures a different type checker | The plan's tool name is not repository configuration; read the configured hook or CI job for the invariant |
| Attempt 3 | Ran the plan-named type checker from the ambient `PATH` installation | The unconfigured tool reported errors across many files that the change did not touch | An ambient unconfigured tool is not the repository's check, and its output is not evidence about the change |

## Results & Parameters

### Configuration

```yaml
plan_verification_toolchain:
  authority_sources:
    - .pre-commit-config.yaml
    - .github/workflows/*.yml
    - pyproject.toml
    - CONTRIBUTING.md
  test_command: "<project-interpreter> -m pytest <node-id> -q"
  type_check_command: "<configured type-check hook entry>"
  ambient_checker_output: not evidence
  disclosure_fields: [plan-command, failure-output, configured-substitute, reason, limits]
```

### Expected Output

- The named invariant has evidence from the repository's configured toolchain.
- The delivery record states the plan command, its failure, the configured substitute, and the reason.
- No unrelated file is edited to satisfy an unconfigured tool, and no new tool is installed only for the plan text.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A Python service repository | Implementation of an approved plan whose verification table named a bare interpreter and a checker the repository does not configure | The bare interpreter failed to import the package, the project environment passed the focused tests, the configured pre-commit type-check hook passed, and the ambient unconfigured checker reported errors in unrelated files. Detail in [notes](plan-verification-repo-configured-toolchain.notes.md). |

## References

- [Plan verification commands are dry-run before approval](plan-verification-commands-are-dry-run-before-approval.md)
- [Verification gate: zero-test false pass](testing-verification-gate-zero-test-false-pass.md)
- [Pre-commit hooks and linting configuration](pre-commit-hooks-and-linting-config.md)
- [A borrowed Python environment runs the wrong worktree](borrowed-python-env-runs-wrong-worktree.md)
- [Plan test must match the repo's real runner](plan-test-must-match-repo-runner.md)
