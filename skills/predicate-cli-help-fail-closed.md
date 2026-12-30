---
name: predicate-cli-help-fail-closed
license: BSD-3-Clause
description: "Make a predicate helper that a shell gate evaluates as an exit-0 condition fail closed on help and usage arguments. Use when a gate runs `if python3 helper.py VALUE; then exempt-or-allow; fi`, the helper has a `--help` or `-h` branch, and the value can be untrusted; only an exact match may exit 0, and help or usage must exit non-zero."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [cli, predicate, exit-code, fail-closed, shell, gate, help, usage-error, untrusted-input, argparse]
---

# Predicate CLI Help Exits Non-Zero

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Stop a boolean CLI predicate from returning exit 0 for a help or usage request when a shell gate interprets exit 0 as a match. |
| **Outcome** | The helper reserves exit 0 for a recognized value, returns a non-zero usage code for `--help` and `-h`, and the gate keeps the default checks for every other value. |

## When to Use

- A shell or CI step gates a behavior on the helper exit status: `if python3 helper.py "$value" >/dev/null; then exempt-or-allow; fi`.
- The helper compares a value against a small trusted set, such as bot author logins, labels, branch names, paths, or environment names.
- The helper also supports `--help` or `-h`, and its first revision returns 0 from that branch like a general-purpose CLI.
- The candidate value comes from an untrusted field such as pull-request metadata, a commit message, a file name, or a header.
- A test asserts that `--help` exits 0 and must change for a predicate helper.

## Verified Workflow

### Quick Reference

```bash
# The shell gate: exit 0 means "value matches the trusted set".
if python3 gate/policy_helper.py "$value" >/dev/null; then
  exempt=1
else
  exempt=0
fi
[ "$exempt" = 1 ] || run_human_checks
```

```python
EXIT_MATCH = 0
EXIT_NO_MATCH = 1
EXIT_USAGE = 2


def main(argv: list[str] | None = None) -> int:
    args = list(sys.argv[1:] if argv is None else argv)
    if args and args[0] in ("--help", "-h"):
        print(__doc__)
        return EXIT_USAGE          # 0 would arm the gate
    value = args[0] if args and args[0] != "-" else sys.stdin.read().strip()
    return EXIT_MATCH if is_trusted_value(value) else EXIT_NO_MATCH
```

### Suggested Approach

Write the gate contract before the parser. Exit 0 is a positive match. Every other exit code keeps the default checks in effect.

1. Reserve exit 0 for one exact match against the trusted set. Strip whitespace only when that normalization is part of the contract.
2. Return a separate non-zero usage code (for example 2) for `--help`, `-h`, and invalid usage. Print the usage text if you want, but do not let the process exit 0.
3. Treat a missing, empty, blank, or non-string value as a non-match. Read the value from stdin only through an explicit marker such as `-`.
4. Do not rely on the value domain to exclude flag strings. The helper contract must hold for any argument.
5. Pass untrusted values to the helper as one argument from a shell variable. Do not interpolate the value into the script text.
6. Keep the script path in the trusted checkout so the pull request under evaluation cannot replace the helper that gates it.
7. Test the module entrypoint as a subprocess, not only the imported function. Assert the exit code for each branch: each match form returns 0 with empty stdout; a human or impostor value returns 1; empty stdin returns 1; `--help`, `-h`, and `--help <value>` return 2.
8. Test the workflow wiring. Assert that each gate step invokes the canonical helper and that no literal identity comparison remains in the run script.

A general-purpose CLI can keep the `argparse` convention that `--help` exits 0. A predicate helper that a shell gate evaluates by exit status cannot. Help is a usage request, not a match. Keep the two contracts separate and test the predicate contract directly.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | --------------- |
| Attempt 1 | Implemented `--help` and `-h` as `print(__doc__); return 0`, the common console-script convention. | The gate ran `if python3 helper.py "$value"; then exempt; fi`. A value equal to `--help` or `-h` exited 0, so the gate treated the value as a trusted match and skipped the human checks. | In an exit-0 predicate helper, the help and usage branches must return a non-zero code. Only an exact match may return 0. |
| Attempt 2 | Changed the help branch but kept the old test that asserted `--help` exits 0. | The test encoded the fail-open contract and would reject the fix. | Test the gate contract: help exits non-zero (2), never 0, and a trailing value stays a usage error. |
| Attempt 3 | Tested only the library predicate function, not the process exit code. | The fail-open branch lived in `main()` argument handling, so the library test could not catch it. | Run the entrypoint as a subprocess and assert the exit codes for help, non-match, match, and empty input. |

## Results & Parameters

### Configuration

```yaml
predicate_exit_codes:
  match: 0
  no_match: 1
  help_or_usage: 2
gate_rule: "only exit 0 arms the match; every other exit code applies the default checks"
```

### Expected Output

- Match value: exit 0, no stdout.
- Non-match, empty, or blank value: exit 1.
- `--help`, `-h`, or a usage error: exit 2, with usage text when requested.
- Shell gate: the default checks run for every value except an exact match.

## Verified On

| Project | Context | Details |
| ------- | --------- | ------- |
| A private repository | Pull-request policy gate | The first helper returned 0 for `--help` and `-h`. The repaired helper returns 2, and subprocess tests cover both identity forms, non-matches, empty stdin, and both help flags. |

## References

- [Console Scripts Exit-Code Discipline](console-scripts-exit-code-discipline.md)
- [Acceptance Check Receipt Requires Explicit Success](acceptance-check-receipt-requires-explicit-success.md)
- [Shared Predicate for Gate and Discovery Parity](shared-predicate-gate-discovery-parity.md)
