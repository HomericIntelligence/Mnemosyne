---
name: cli-probe-parameter-validation-precedence
license: BSD-3-Clause
description: "Reproduce or verify a CLI defect that runs in the command body without stopping at the framework's parameter validation. Use when a probe with an invalid flag value exits 2 with a missing-option, missing-argument, or nonexistent-file error; when a reported body-level failure exits 1 on stdout but the probe returns a usage refusal; or when a branch comparison treats any exit-2 result as a pass."
category: testing
date: 2026-12-18
version: "1.0.0"
user-invocable: false
tags: [cli, typer, click, argparse, validation, probe, defect-reproduction, exit-code, stdout, stderr, usage-error]
---

# CLI Probe After Parameter Validation

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-18 |
| **Objective** | Reach and observe a command-body CLI defect without letting the parser's parameter validation stop the probe first. |
| **Outcome** | Operational. An offline CLI review showed the trap and its remedy: probes that omitted a required option or passed an absent path returned the framework usage error with exit code 2, until valid staging let the body branch run and show its exit 1 on stdout. |

The rule: a CLI framework validates parameters before the command body runs. Click, Typer, and
argparse reject a missing required option, a missing required argument, a bad option type, or a
missing file (`exists=True`) with exit code 2 and a usage message. A defect in the command body is
not observable in that result. An exit-2 refusal is evidence for the defect only when the command
reached the branch under test.

## When to Use

- You reproduce or verify a reported CLI defect whose failing check runs in the command body: an
  enum or range check, a cross-option check, state resolution, or request construction.
- A probe with invalid body input exits 2 with `Missing option ...`, `Missing argument ...`, or
  `Invalid value for '<argument>': File ... does not exist`.
- The issue reports exit code 1 and a message on stdout, but your probe shows the framework's styled
  usage box on stderr.
- You compare a defect branch with a fixed branch, and both "pass" because both exit 2.
- A nested subcommand has required options or path arguments that are unrelated to the branch under
  test.

## Verified Workflow

### Quick Reference

```bash
# 1. Read the command signature and its parser-level constraints.
mycli submit --help

# 2. Supply every required option and an existing scratch input file.
printf '{}\n' > /tmp/probe-input.jsonl

# 3. Keep one invalid value only: the value named in the defect report.
mycli submit --mode bogus --model demo/model /tmp/probe-input.jsonl \
  >stdout.txt 2>stderr.txt
echo "rc=$?"
```

Look at the message text and the stream, not only the exit code. `Missing option`, `Missing
argument`, and `File ... does not exist` come from the parser; the body check did not run.

### Suggested Approach

1. **Locate the check before you write the probe.** Read the command signature and the handler.
   Parse-time gates are visible in the signature: an option without a default, an argument with
   `exists=True`, option types, and choice values. A check inside the function body runs after all
   of these pass.
2. **Stage valid input for every parser-level requirement.** Use a scratch file that exists for
   path arguments. Fill every required option with a valid value. Keep the one value named by the
   defect invalid so the body check fails before the command can perform real work.
3. **Record exit code and stream separately.** Redirect stdout and stderr to different files.
   Framework usage errors write to stderr and exit 2. A body check that calls `echo` and raises
   `typer.Exit(1)` or `sys.exit(1)` writes to stdout and exits 1. A result on stderr with exit 2
   did not reach the body.
4. **Do not count a usage error as fix evidence.** When the output names a missing option, a
   missing argument, or an absent file, add the missing requirement and run the probe again. The
   probe is complete only when the output comes from the reported branch.
5. **Check the failing branch in the source at the tested revision.** Confirm that the branch
   exists in the checkout that the binary runs from. Quote the source lines, the exit code, and the
   stream in the report. Use the resolved binary path so that a different installed client or a
   stale environment cannot supply the result (see the related evidence-binding skills below).
6. **Probe each member of a reported validation family separately.** Use the same valid staging
   for each flag value. Compare every row's exit code and stream against the documented usage
   contract.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | --------------- |
| Invalid value with no required option | Ran `<cli> submit --mode bogus <input>` without `--model` | Click stopped first with `Missing option '--model'`, exit 2 on stderr; the body check never ran | Supply every required option before you judge the body check |
| Invalid value with an absent input file | Passed a path that does not exist for a file argument | The framework rejected the path with `Invalid value for 'input_file': File ... does not exist`, exit 2; the body check never ran | Create a scratch file that passes `exists=True` and the argument type |
| Read exit 2 as "defect fixed" | Treated the usage refusal as the fixed contract | The probe never entered the branch under test; it measured the parser only | Assert the message text, the stream, and the exit code; parser usage errors are not body evidence |
| Corrected one parser-level gate at a time | Added the missing option, then the file, then the model option, one run per gate | Each run stopped at the next missing requirement and repeated the same misread | List all parser-level requirements from `--help` and the signature in one pass |

## Results & Parameters

### Configuration

```yaml
probe_staging:
  required_options: "all supplied with valid values"
  path_arguments: "existing local scratch file; passes exists and type validation"
  invalid_value: "one value only — the value named in the defect report"
probe_record:
  exit_code: captured
  stdout: separate file
  stderr: separate file
parser_usage_error:
  exit_code: 2
  stream: stderr
  text: "Missing option / Missing argument / Invalid value for ...: File ... does not exist"
body_check_defect_signal:
  example: "exit 1, one body message on stdout (or the contract the issue names)"
```

### Expected Output

- With valid staging, the body branch runs and shows the reported exit code and stream.
- A probe with a parser usage message is recorded as "not reached", not as "defect fixed".
- The report names the parser requirement that stopped the early probe and the valid staging used
  to pass it.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Public Comet repository | Offline CLI review, 2026-11-11; no gateway, cluster, or database access | [notes.md](cli-probe-parameter-validation-precedence.notes.md) |

## References

- [cli-input-file-prevalidation](cli-input-file-prevalidation.md) — convert missing-file tracebacks into parse-time usage errors
- [live-cli-sweep-invariants](live-cli-sweep-invariants.md) — bound expected refusals before you treat them as passes
- [borrowed-python-env-runs-wrong-worktree](borrowed-python-env-runs-wrong-worktree.md) — bind probe evidence to the resolved package path
- [Click parameters and validation](https://click.palletsprojects.com/en/stable/parameters/)
