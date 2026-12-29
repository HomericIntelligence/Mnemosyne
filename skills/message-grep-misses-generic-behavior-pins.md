---
name: message-grep-misses-generic-behavior-pins
description: "Find every test that pins a behavior before you change it: grepping the error message finds only literal-match pins, while parametrized or generically matched tests pin the same behavior invisibly. Use when: (1) you change or remove an error-raising behavior, (2) a post-change test run still fails on a pin the message grep did not surface, (3) you enumerate the blast radius of a contract change, or (4) you append detail to an existing message and must decide which pins still pass."
category: testing
date: 2026-12-29
version: "1.1.0"
user-invocable: false
tags: [test-pin, error-contract, grep-lower-bound, parametrized-test, contract-change, full-file-run, behavior-change, test-discovery, message-widening, exact-equality-pin, prefix-match]
---

# Message Grep Misses Generic Behavior Pins

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Enumerate every test that pins a behavior before you change the behavior, and decide which pins survive when a message only gains detail. |
| **Outcome** | Operational. A scheduler-observer raise behavior changed; the message grep found two pins and both were rewritten, then a full-file run failed on a third pin — a parametrized rejection test whose assertion matched a generic prefix and never contained the distinctive message. A widen-only change survives pattern pins and breaks exact-equality pins on the changed message; an exact pin on a sibling message is not a blocker. |

## When to Use

- You change, remove, or reword an error-raising behavior or a diagnostic message.
- You need the complete blast radius of a contract change before you edit.
- A post-change test run fails on a pin your discovery greps never surfaced.
- You append detail to an existing message and keep its original wording.
- You decide whether a message change needs test edits, or whether an exact pin on a related message blocks it.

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

### Widening a Message Without Breaking Pins

When a change adds detail to an existing message and keeps the original phrase, classify the pins on that message before you edit tests:

| Pin form | Example shape | Result of appended detail |
| --- | --- | --- |
| Pattern or substring | `pytest.raises(..., match="<phrase>")` or `"<phrase>" in str(error)` | Survives while `<phrase>` stays a contiguous substring |
| Exact equality | `str(error) == "<full text>"` or `error.args == ("<full text>",)` | Fails; update the pin or do not widen that message |
| Sibling message | Exact pin on a different message with the same category prefix | Not a pin on the changed message; not a blocker |

1. Keep the original phrase unbroken. Append the detail after it. A `match=` regex uses a search, so the original phrase still matches a suffix.
2. Find exact-equality pins on the message you widen: `grep -rnE 'str\(.*\) ==|args ==|== "<phrase>"' tests/`. Map each hit to the raise that produces its text.
3. Do not block a widen-only change because a different raise in the same module or message family has an exact-equality pin.
4. If the widened message does have an exact-equality pin, update that pin in the same change and name the new full text in the test.
5. Run the owning files. The run confirms the classification.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Message-grep alone as the pin enumeration | Grepped the distinctive error message, found two literal pins, rewrote both, and prepared delivery | A full-file run then failed on a third pin: a parametrized rejection test whose assertion matched a generic prefix. It pinned the same old behavior but never contained the distinctive message string | The message is a weak index into behavior pins. The raise site and the owning file are the strong indexes; the full-file run is the authority |
| Treated a sibling exact pin as a blocker | Found an exact-equality pin (`str(error) == "<other message>"`) in the same module and rejected a widen-only message change | The pin asserted a different raise path; the widened message had only a pattern pin, which still matched the appended detail | Map each exact pin to its raise path. Only a pin on the widened message blocks the change or needs an edit |

## Results & Parameters

### Configuration

No runtime configuration. The copyable decision rows:

```text
message-grep hits        -> literal pins only; a lower bound
raise-site grep          -> generic-match and parametrized pins
full-file run            -> the authoritative enumeration
every run failure        -> a pin to re-pin consciously, not noise
bookkeeping keyed by test identity -> update keys with the rename
pattern pin on widened message    -> survives while the original phrase stays contiguous
exact pin on widened message      -> breaks; update the pin or do not widen
exact pin on sibling message      -> not a pin on the changed message
```

### Expected Output

- The pre-edit enumeration includes every pin; the post-change run of the owning files is green.
- No stale test-identity keys remain in duration, sharding, or allowlist registries.
- A widen-only message change records the pin form that covers the changed message.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal multi-model inference platform | Scheduler-observer contract change, December 2026 | A raise behavior changed to a normalization; the message grep found two pins, and the full-file run found a third (parametrized, generic-match) whose two stale cases were pruned from eight valid ones. See [notes](message-grep-misses-generic-behavior-pins.notes.md). |
| A service that validates a service-owned directory layout | Plan review of a refusal message widened with path and metadata detail, December 2026 | The widened refusal had a pattern pin; the only exact-equality pin named a different refusal on a race path. Generalized; see [notes](message-grep-misses-generic-behavior-pins.notes.md). |