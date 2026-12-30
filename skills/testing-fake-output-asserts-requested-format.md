---
name: testing-fake-output-asserts-requested-format
license: BSD-3-Clause
description: "Test doubles that fake an external command must assert the complete argv and the output contract, and the caller must check the exit status before it parses stdout. Use when: (1) faking a CLI whose output format is a parameter, (2) writing (key,value) row parsers, (3) a shared wrapper appends a flag that a subcommand rejects, (4) a fake passes tests but the real command returns nothing or exits non-zero."
category: testing
date: 2026-12-30
version: "1.1.0"
user-invocable: false
verification: verified-local
tags: [pytest, test-double, fake, argv, contract, parsing, cli, wrapper, flag-rejection, exit-status, subcommand]
---

# Test Doubles Must Assert the External Command Contract

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-30 |
| **Objective** | Stop defects where a fake passes every test but the real external command returns empty, malformed rows, or a non-zero exit |
| **Outcome** | Two observed defects: a scheduler client requested one output format and parsed another, and a repository-scoped wrapper appended a flag that a raw API subcommand rejects. In both cases every production read returned nothing while tests stayed green. The repairs assert the complete argv, check the exit status before parsing, and probe the real adapter against the real CLI. |
| **Verification** | verified-local |

## When to Use

- A function takes an output-format string (or any parameterized shape) and passes it to an external command, then parses the command's stdout.
- A test fake returns hand-written rows that happen to satisfy the parser under test.
- A unit test suite is green while the real integration silently returns nothing, nulls, or empty lists.
- You write or review a `(key, value)` row parser whose column layout comes from a format parameter.
- A shared command wrapper appends a flag or option to every call, and a subcommand rejects that flag.
- A read returns `None` or an empty value on a non-zero exit, and the caller interprets that as an absent resource.

## Verified Workflow

### Quick Reference

```python
# Wrong: the fake invents the shape the parser wants.
# The real command was asked for a single field, so no pipe ever appears.
def fake_run(argv):
    return CompletedProcess(argv, 0, "job-1|worker-node\n", "")

# Right: the fake asserts the requested format and derives stdout from it.
def fake_run(argv):
    fmt = argv[argv.index("-o") + 1]
    assert fmt == "%i|%N"          # the contract under test
    fields = [f for f in fmt.split("|") if not f.startswith("%")]
    rows = [("4169988", "worker-node")]
    out = "".join("|".join([row[0], *fields]) + "\n" for row in rows)
    return CompletedProcess(argv, 0, out, "")
```

For a wrapper-injected flag, assert the complete argv after all wrappers and check the exit status before you parse stdout:

```python
def read_head(transport, owner, repo, branch):
    result = transport.call(
        ["api", f"repos/{owner}/{repo}/branches/{branch}", "--jq", ".commit.sha"],
        check=False,
    )
    if result.returncode != 0:
        return None
    return result.stdout.strip() or None

def fake_call(argv, **kwargs):
    assert argv == ["api", "repos/org/repo/branches/branch-a", "--jq", ".commit.sha"]
    return CompletedProcess(argv, 0, "a" * 40, "")
```

### Suggested Approach

1. Find the format parameter at the boundary: the argument the caller passes to the
   external command (`-o` for a scheduler CLI, `--format`, a template string).
2. Make the fake read that parameter from the argv it received and assert it equals
   the exact format the production caller sends. An unexpected format fails the test
   instead of silently parsing wrong rows.
3. Derive the fake's stdout from the asserted format: render the fixture rows through
   the same field layout the command would emit. The fake can no longer emit a shape
   the parser was never asked for.
4. Add one regression test with the mismatched shape: a single-column line against a
   two-column parser must parse to nothing (empty, None, or a skipped row), and the
   caller must treat that as "unknown", never as a usable value.
5. If a parser reads positional fields, parse from the format string too: split the
   requested format on the separator, then read the field at the same position. A
   parser that hardcodes "second column" breaks the moment the format changes.

### Wrapper-Injected Option Rejected by a Subcommand

A shared wrapper adds an option to every command. A subcommand can reject that option. For example, a repository-scoped forge CLI wrapper appends `--repo` to every command. Its pull-request subcommands accept `--repo`, but its raw API subcommand rejects it with a non-zero exit.

1. Print the complete argv that reaches the process, after all wrappers. Do not inspect only the list the caller built.
2. Compare each wrapper-injected option with the target subcommand's accepted flags. If the subcommand rejects the option, call the unwrapped transport directly and put the full scope in the request path or payload.
3. Make the fake assert the complete argv, including the absence of the rejected flag. Do not accept arbitrary keyword arguments without a check.
4. Check the exit status before you parse stdout. Return the failure value on a non-zero exit and log the status. Do not let a failed read look like an absent resource.
5. Probe the real adapter against the real CLI with read-only inputs: a valid target, a missing target, and a malformed result. Confirm the exit status, the argv, and the failure value for each. A fake cannot prove that the real CLI accepts the wrapper-injected flag.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Fake rows shaped for the parser | Unit fakes returned `id\|value` lines | The production caller requested a single-field format, so real output had no separator; the parser read the empty second field and every live call returned empty while tests stayed green | The fake must validate the argv it receives; a fake that ignores argv cannot catch a caller that requests the wrong shape |
| Parser read positional columns | The parser unpacked `(id, value)` pairs | With one requested field the whole line became the first element and the second was always empty | Derive field positions from the requested format, not from habit |
| Trusting green unit tests | Kept the suite as the safety net | The fakes and the parser agreed on a shape the real command never produced | A test double that does not assert its inputs verifies nothing about the caller's contract |
| Fake accepted any argv and keyword arguments | The unit fake returned a valid head for any command. A shared repository-scoped wrapper appended `--repo` to `gh api`, which rejects that flag | Every production read exited non-zero with empty stdout, returned "absent", and caused the caller to reject every valid result | Assert the complete argv after all wrappers, check the exit status before parsing, and probe the real CLI with a read-only call |

## Results & Parameters

### Configuration

- The fake asserts the exact format string the production caller sends.
- Fixture rows are rendered through the requested format before the fake returns them.
- One test covers the mismatched shape and asserts the caller reports "unknown".
- The fake asserts the complete argv after all wrappers, including the absence of rejected flags.
- The caller checks the exit status before it parses stdout; a failed read returns the failure value.
- Regressions cover the exact argv, a non-zero exit, and malformed stdout for the real adapter.

### Expected Output

- A caller that requests the wrong format or gets a rejected wrapper flag fails the test with the argv in the message.
- A parser that reads a missing field yields an empty value that the caller treats as
  unknown, not as a valid result.
- A non-zero exit yields the failure value that the caller treats as absent or unverified, never as a valid result.

## Verified On

| Project | Area | Notes |
|---------|------|-------|
| Scheduler-facing Python service | Job lookup and job placement | Detail in the notes file |
| Repository-scoped forge CLI adapter | Branch-head read with shared wrapper | Detail in the notes file |

## References

- [Testing notes](testing-fake-output-asserts-requested-format.notes.md)
