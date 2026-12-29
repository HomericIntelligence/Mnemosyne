---
name: message-grep-misses-generic-behavior-pins
description: "Find every test that pins a behavior before you change it: grepping the error message finds only literal-match pins, while parametrized or generically matched tests pin the same behavior invisibly. Use when: (1) you change or remove an error-raising behavior, (2) a post-change test run still fails on a pin the message grep did not surface, (3) you enumerate the blast radius of a contract change."
category: testing
date: 2026-12-28
version: "1.0.0"
user-invocable: false
tags: [test-pin, error-contract, grep-lower-bound, parametrized-test, contract-change, full-file-run, behavior-change, test-discovery]
---

# Message Grep Misses Generic Behavior Pins

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-28 |
| **Objective** | Enumerate every test that pins a behavior before you change the behavior. |
| **Outcome** | Operational. A scheduler-observer raise behavior changed; the message grep found two pins and both were rewritten, then a full-file run failed on a third pin — a parametrized rejection test whose assertion matched a generic prefix and never contained the distinctive message. |

## When to Use

- You change, remove, or reword an error-raising behavior or a diagnostic message.
- You need the complete blast radius of a contract change before you edit.
- A post-change test run fails on a pin your discovery greps never surfaced.

Do not use this entry for: finding pins by test name or fixture (a name grep is a different index); coverage analysis; or flaky-test triage.

## Verified Workflow

### Quick Reference

```bash
# 1. Literal pins — the distinctive message fragment. A lower bound, not the set.
grep -rn "<distinctive message fragment>" tests/
# 2. Generic pins — search the raise site, not the message.
grep -rn "<raise function or error class>" tests/ | grep -iE "raises|pytest.raises"
# 3. The authoritative enumeration — run the file that owns the contract.
python -m pytest tests/<owning-file> -q
```

### Suggested Approach

1. Treat message-grep hits as a lower bound. A test that asserts with a generic prefix (`match="Slurm"` over `match="Slurm pending observation has ..."`), or a parametrized case over record shapes, pins the same behavior without ever containing the distinctive string.
2. Grep the raise site — the function name or error class — and intersect with raise-assertion lines. Pins that target the operation surface use the site, not the message.
3. Run the whole owning file before delivery, not just the grep hits. The run is the authoritative enumeration; every failure is a pin to re-pin consciously, never noise to silence.
4. Re-pin each discovered case to the new contract: keep cases that still hold, invert cases whose contract changed, delete cases whose behavior no longer exists. When the file carries measured-duration or sharding bookkeeping keyed by test identity, update those keys in the same change so stale entries do not outlive the rename.
5. If the run surfaces pins in files outside your change set, widen the run before editing; the contract's tests can live in more than one file.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Message-grep alone as the pin enumeration | Grepped the distinctive error message, found two literal pins, rewrote both, and prepared delivery | A full-file run then failed on a third pin: a parametrized rejection test whose assertion matched a generic prefix. It pinned the same old behavior but never contained the distinctive message string | The message is a weak index into behavior pins. The raise site and the owning file are the strong indexes; the full-file run is the authority |

## Results & Parameters

### Configuration

No runtime configuration. The copyable decision rows:

```text
message-grep hits        -> literal pins only; a lower bound
raise-site grep          -> generic-match and parametrized pins
full-file run            -> the authoritative enumeration
every run failure        -> a pin to re-pin consciously, not noise
bookkeeping keyed by test identity -> update keys with the rename
```

### Expected Output

- The pre-edit enumeration includes every pin; the post-change run of the owning files is green.
- No stale test-identity keys remain in duration, sharding, or allowlist registries.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal multi-model inference platform | Scheduler-observer contract change, December 2026 | A raise behavior changed to a normalization; the message grep found two pins, and the full-file run found a third (parametrized, generic-match) whose two stale cases were pruned from eight valid ones. See [notes](message-grep-misses-generic-behavior-pins.notes.md). |