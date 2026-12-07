---
name: testing-fake-output-asserts-requested-format
license: BSD-3-Clause
description: "Test doubles that fake external-command output must assert the argv they receive and derive their stdout from the requested output format. Use when: (1) faking a CLI whose output format is a parameter, (2) writing (key,value) row parsers, (3) a fake passes tests but the real command returns nothing."
category: testing
date: 2026-12-07
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [pytest, test-double, fake, argv, contract, parsing, cli]
---

# Test Doubles Must Assert the Requested Output Format

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-07 |
| **Objective** | Stop a class of bugs where a fake passes every test but the real external command returns empty or malformed rows |
| **Outcome** | Found a live defect where a scheduler client requested one output format and parsed another; every production lookup returned empty. Rebuilt the client and made the test doubles assert the argv-to-output contract |
| **Verification** | verified-local |

## When to Use

- A function takes an output-format string (or any parameterized shape) and passes it to an external command, then parses the command's stdout.
- A test fake returns hand-written rows that happen to satisfy the parser under test.
- A unit test suite is green while the real integration silently returns nothing, nulls, or empty lists.
- You write or review a `(key, value)` row parser whose column layout comes from a format parameter.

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

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Fake rows shaped for the parser | Unit fakes returned `id\|value` lines | The production caller requested a single-field format, so real output had no separator; the parser read the empty second field and every live call returned empty while tests stayed green | The fake must validate the argv it receives; a fake that ignores argv cannot catch a caller that requests the wrong shape |
| Parser read positional columns | The parser unpacked `(id, value)` pairs | With one requested field the whole line became the first element and the second was always empty | Derive field positions from the requested format, not from habit |
| Trusting green unit tests | Kept the suite as the safety net | The fakes and the parser agreed on a shape the real command never produced | A test double that does not assert its inputs verifies nothing about the caller's contract |

## Results & Parameters

### Configuration

- The fake asserts the exact format string the production caller sends.
- Fixture rows are rendered through the requested format before the fake returns them.
- One test covers the mismatched shape and asserts the caller reports "unknown".

### Expected Output

- A caller that requests the wrong format fails the test with the argv in the message.
- A parser that reads a missing field yields an empty value that the caller treats as
  unknown, not as a valid result.

## Verified On

| Project | Area | Notes |
|---------|------|-------|
| Scheduler-facing Python service | Job lookup and job placement | Detail in the notes file |

## References

- [Testing notes](testing-fake-output-asserts-requested-format.notes.md)
