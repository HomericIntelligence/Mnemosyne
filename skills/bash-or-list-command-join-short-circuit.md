---
name: bash-or-list-command-join-short-circuit
license: BSD-3-Clause
description: "Detect when two guarded shell commands joined on one line short-circuit the second command. Use when a template or rendered script contains `cmd_a || status=1  cmd_b || status=1`, when a plan or review calls the join cosmetic or behavior-neutral, or when a test for a command-separation repair passes with return-0 stubs or text-presence assertions."
category: debugging
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - bash
  - shell
  - or-list
  - short-circuit
  - assignment-prefix
  - command-join
  - template-render
  - jinja
  - behavior-first
  - invocation-record
  - vacuous-test
---

# Bash OR-List Command Join Short-Circuits the Second Command

## Overview

| Field | Value |
| ------- | -------- |
| **Date** | 2026-12-29 |
| **Objective** | Detect when joining two guarded shell commands on one line makes the second command conditional, prove the behavior with a scratch execution, and gate the repair with a test that fails on the joined render. |
| **Outcome** | Operational. A plan-review session confirmed the short-circuit with a minimal Bash experiment and rejected a behavior-neutral claim. |

In Bash, `cmd_a || status=1  cmd_b || status=1` is one OR list. The
`status=1` token is an assignment prefix of the single simple command `cmd_b`.
The list short-circuits: when `cmd_a` succeeds, `cmd_b` does not run. A line
join can therefore drop a cleanup step on the success path without an error.

## When to Use

- A rendered shell script or template contains a line with two guarded commands, such as `cmd_a || status=1  cmd_b || status=1`.
- A missing newline after a template block tag, such as `{% endif %}`, joins two commands on one rendered line.
- A plan, issue, or review calls the joined line cosmetic, behavior-neutral, or says that both commands still execute.
- A test covers a command-separation repair, but its stubs return 0 without recording calls, or it asserts only text presence in the rendered script.
- A teardown or cleanup step is present in the source text but does not run after the first guarded command succeeds.

## Verified Workflow

### Quick Reference

```bash
# Record each stub call, then compare the joined and separated forms.
cmd_a() { printf 'a\n' >> "$LOG"; return 0; }
cmd_b() { printf 'b\n' >> "$LOG"; return 0; }
status=0
cmd_a || status=1  cmd_b || status=1      # records only a
cmd_a || status=1; cmd_b || status=1      # records a and b
```

### Suggested Approach

1. **Read the parse.** Bash expands `cmd_a || status=1 cmd_b || status=1` as `cmd_a || (status=1 cmd_b) || status=1`. The second command runs only when the first command fails. When the first command succeeds, the OR list skips the second command and sets no status flag.
2. **Separate the join defect from other symptoms.** `bash -n` accepts the joined line because the syntax is valid. An extracted-function test can fail first on an unbound variable under `set -u`, which hides the control-flow change. Record the skipped command as its own defect.
3. **Prove the behavior by execution.** Run a minimal scratch Bash script with stubs that append their name to a marker file and return 0. Run the joined line and the two separated lines in the same script. The joined run records only the first command. Do not accept "both commands still execute" from prose when this experiment is cheap.
4. **State the real impact.** A repair that restores the newline changes behavior: it restores the skipped command on the success path. Write that in the plan, issue, or review. Do not call the repair behavior-neutral.
5. **Require a discriminating regression gate.** A stub `cmd_b() { return 0; }` records nothing, so the joined and repaired renders both pass it. A rendered-text substring assertion also holds on both forms because the command text is present in the same line. Use a stub that appends each call or its argument to a file and assert that both expected calls ran. The gate fails on the joined render and passes after the newline restore. A text check or a count for a different command on another line does not discriminate.
6. **Inspect rendered template output.** When a template emits conditional shell lines, render each affected variant and read the lines near the block tags. A tag placed directly before content joins that content to the line. See [template-render-variant-review](template-render-variant-review.md) for the variant render and diff method.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Accepted the claim that the joined form still executes both commands | Treated the one-line join as cosmetic and the newline repair as behavior-neutral | Bash parses the second command as an assignment-prefixed simple command on the right side of the OR operator; it runs only when the first command fails, so the success path skipped it without a status flag | Run a minimal scratch Bash experiment with recording stubs before you accept a behavior-neutral claim about a compound shell line |
| Gated the repair with a return-0 stub and a text assertion | Added the missing environment variables so the existing behavior test passed; asserted the repaired line text and a count for a different command | The stub recorded no calls, so the test passed with the joined line still present; text presence and another line's count are identical on the joined and repaired renders | Record stub invocations and assert that both expected calls execute; the gate must fail on the joined render |
| Relied on the syntax check | Ran `bash -n` on the rendered script and saw no error | The joined form is valid shell syntax; the defect is control flow, not syntax | Pair parse checks with a behavior test that distinguishes the two forms |

## Results & Parameters

### Configuration

```bash
# Joined line: the second command is conditional on the first command failing.
cmd_a || status=1  cmd_b || status=1

# Repaired lines: both commands run in sequence.
cmd_a || status=1
cmd_b || status=1
```

### Expected Output

- Scratch run of the joined line with the first stub returning 0: the marker file contains only `a`.
- Scratch run of the separated lines with the first stub returning 0: the marker file contains `a` and `b`.
- Scratch run of the joined line with the first stub returning 1: both commands run.
- Invocation-recording regression gate: fails on the joined render and passes after the newline restore.

## Verified On

- One plan-review session on a template-rendered shell cleanup function: a scratch Bash experiment with recording stubs proved that the joined line skipped the second command on the success path. The source and test claims were verified statically at the review base commit, and the regression gate was specified for the implementation run.

## References

- [Bash Reference Manual: Lists of Commands](https://www.gnu.org/software/bash/manual/html_node/Lists.html)
- [Bash Reference Manual: Simple Command Expansion](https://www.gnu.org/software/bash/manual/html_node/Simple-Command-Expansion.html)
- [template-render-variant-review](template-render-variant-review.md)
- [testing-non-vacuous-regression-guards-behavior-unchanged](testing-non-vacuous-regression-guards-behavior-unchanged.md)
