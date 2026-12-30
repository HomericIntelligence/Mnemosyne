---
name: testing-fake-output-asserts-requested-format
license: BSD-3-Clause
description: "Test doubles for external-command adapters must assert the exact composed argv and derive output from the requested format. Use when: (1) faking a CLI whose output format is a parameter, (2) a fake passes tests but the real command returns nothing or rejects a command, (3) a shared command runner adds a global flag that a subcommand rejects, or (4) testing a new read method on an adapter whose higher-level fakes return parsed data."
category: testing
date: 2026-12-30
version: "1.1.0"
user-invocable: false
verification: verified-local
tags: [pytest, test-double, fake, argv, contract, parsing, cli, command-runner, flag-injection]
---

# Test Doubles Must Assert the Composed Command Contract

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-30 |
| **Objective** | Stop a class of bugs where a fake passes every test but the real external command returns empty, malformed, or rejected output |
| **Outcome** | Found two defects of the same class. One deployed client requested one output format and parsed another and received a repaired client and contract tests. One adapter method in a proposed change sent a command through a shared runner that added a flag the subcommand rejects; every live read returned a failure sentinel while the suite stayed green. The rule from both cases: assert the exact composed argv-to-output contract and cover the failure path. |
| **Verification** | verified-local |

## When to Use

- A function takes an output-format string (or any parameterized shape) and passes it to an external command, then parses the command's stdout.
- A test fake returns hand-written rows that happen to satisfy the parser under test.
- A unit test suite is green while the real integration silently returns nothing, nulls, or empty lists.
- You write or review a `(key, value)` row parser whose column layout comes from a format parameter.
- You add or review a method on an external-command adapter, and a shared runner adds global flags (for example a scope selector) to every argument vector.
- A method catches a nonzero exit and returns a failure sentinel such as `None`; higher-level callers fail closed, and higher-level fakes return parsed data without calling the adapter.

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

For a new adapter method behind a shared runner, assert the argv after the runner composes it:

```python
# Wrong: a higher-level fake returns parsed data and never calls the adapter.
# The shared runner adds "--scope <slug>" to every command. This subcommand
# accepts the scope in its path, so the process rejects "--scope".
def fake_branch_head(branch):
    return "a" * 40

# Right: call the real adapter method and intercept the process runner.
def fake_run(argv, **kwargs):
    assert argv == ["api", "repos/o/r/branches/main", "--jq", ".commit.sha"]
    return CompletedProcess(argv, 0, "a" * 40 + "\n", "")

def test_branch_head_composes_a_valid_argv(monkeypatch):
    monkeypatch.setattr(adapter_module, "run_command", fake_run)
    assert adapter.read_branch_head("main") == "a" * 40

def test_rejected_command_fails_closed(monkeypatch):
    def rejecting_run(argv, **kwargs):
        return CompletedProcess(argv, 1, "", "unknown flag")

    monkeypatch.setattr(adapter_module, "run_command", rejecting_run)
    assert adapter.read_branch_head("main") is None
    assert caller_holds_on_missing_head() is True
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
6. When a method uses a shared command runner, assert the final argument vector that
   the process runner receives. The method's local list is not the contract if the
   runner adds or changes flags.
7. Test a new adapter method through the real adapter class with a fake process
   runner. A fake above the adapter that returns the parsed result does not run the
   command composition.
8. Add one failure-path test for the new method. A nonzero exit must return the
   failure sentinel and log the failed read. The caller must fail closed (hold or
   reject) and must not accept the result.
9. If a fake path supplies the only observed successful value, run one real read
   through the adapter before you report that the method works. A method that returns
   its failure sentinel for every call can still look "safe" in tests.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Fake rows shaped for the parser | Unit fakes returned `id\|value` lines | The production caller requested a single-field format, so real output had no separator; the parser read the empty second field and every live call returned empty while tests stayed green | The fake must validate the argv it receives; a fake that ignores argv cannot catch a caller that requests the wrong shape |
| Parser read positional columns | The parser unpacked `(id, value)` pairs | With one requested field the whole line became the first element and the second was always empty | Derive field positions from the requested format, not from habit |
| Trusting green unit tests | Kept the suite as the safety net | The fakes and the parser agreed on a shape the real command never produced | A test double that does not assert its inputs verifies nothing about the caller's contract |
| Domain fake above the adapter | Tested a new read method with a fake accessor that returned a valid parsed value | The real adapter and its shared runner never ran. The runner added a flag that the subcommand rejects, so every live read returned the failure sentinel and every caller held its item | Test a new adapter method through the real adapter with a fake process runner that asserts the full argv |
| Checked only the method's own argv list | The subcommand list was valid before the shared runner processed it | The composed argument vector is the process contract. A global flag added later can make the subcommand invalid | Assert the argv at the process runner, including flags that the runner adds |

## Results & Parameters

### Configuration

- The fake asserts the exact format string the production caller sends.
- Fixture rows are rendered through the requested format before the fake returns them.
- One test covers the mismatched shape and asserts the caller reports "unknown".
- Adapter command tests assert the complete argv after shared-runner flag injection.
- Each new adapter read has one nonzero-exit test that proves the caller fails closed.

### Expected Output

- A caller that requests the wrong format fails the test with the argv in the message.
- A parser that reads a missing field yields an empty value that the caller treats as
  unknown, not as a valid result.
- An incompatible flag added by a shared runner fails the adapter test with the full
  argv in the message.
- A rejected command returns the failure sentinel, and the caller holds or rejects
  the item.

## Verified On

| Project | Area | Notes |
|---------|------|-------|
| Scheduler-facing Python service | Job lookup and job placement | Detail in the notes file |
| External-command automation adapter | Branch-head read in a stage verification path | Detail in the notes file |

## References

- [Testing notes](testing-fake-output-asserts-requested-format.notes.md)
