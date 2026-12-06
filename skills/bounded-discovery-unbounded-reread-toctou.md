---
name: bounded-discovery-unbounded-reread-toctou
description: "Keep a resource bound effective when parsing is delegated to a component that re-opens the path. Use when a reader discovers config artifacts under a size cap but a loader later re-opens the same path, when a swap between discovery and read grows memory without limit, and when a hostile or racing writer can replace the discovered file."
category: debugging
date: 2026-12-02
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - toctou
  - resource-bound
  - size-cap
  - capture-and-parse
  - adversarial-input
  - config-loading
  - cli-hardening
---

# A Size Cap at Discovery Does Not Bound a Later Re-Open

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-02 |
| **Objective** | Keep a bounded, read-only CLI resource-bound when it delegates parsing of a discovered file to a loader that re-opens the path. |
| **Outcome** | The size cap applied during discovery was void: the loader re-opened the same path without the cap, so a swap of the discovered file to an infinite stream grew process memory without limit (instrumented from kilobytes to gigabytes in tens of seconds). The fix is capture-and-parse: hand the already-capped bytes to the parser through an additive entry point, and give fallback roots one public bounded-read helper. A stat-then-read revalidation narrows the window but does not close it. |

A bound enforced where an artifact is discovered protects only that step. Every later open of the same path re-runs the risk without the bound. If a racing or hostile writer can replace the file between the capped read and the parse, the effective limit is the uncapped one.

## When to Use

- A reader lists or discovers files under an explicit size cap, then passes the path (not the bytes) to a parsing function that opens the file itself.
- The read and the parse live in different components, and a test or routing guard constrains how the parse may be called.
- An adversarial input review asks what happens when a discovered file changes between discovery and read.
- A fallback root (seed, default, or packaged copy) re-opens a path that discovery already inspected.
- You are hardening a read-only command and need the bound to hold against a concurrent swap, not only against a large static file.

Do not use this for a parse of bytes already in memory, or for a reader that owns both discovery and parsing in one function with no intervening boundary.

## Verified Workflow

### Quick Reference

```python
# Before: discovery caps, then delegation re-opens without the cap.
path = discover_under_cap(root, max_bytes=CAP)   # bounded here
record = parse_from_path(path)                    # unbounded re-open here

# After: parse from the capped capture through an additive entry point.
path = discover_under_cap(root, max_bytes=CAP)
text = read_bounded_text(path, max_bytes=CAP)     # one public bounded read
record = parse(text)                              # additive text parameter
```

### Suggested Approach

1. Enumerate every open of a discovered path, including indirect opens inside a shared parser and re-opens on fallback legs. The bound must hold on each one.
2. Prefer capture-and-parse. The capped bytes are already in memory at discovery; parse from them. Give the shared parser an additive keyword-only parameter that accepts the captured text or bytes, so existing callers keep working and guard tests that pin call shapes stay satisfied.
3. Give fallback roots the same bound through one public bounded-read helper (promote a private capped-read function rather than duplicating it). Delete the second, uncapped read of the same file.
4. Keep output byte-exact. Echo the captured text, never a re-read of the path, so the printed artifact is exactly what was validated.
5. Keep routing or guard tests green. When the guard requires a resolver assignment within a fixed line distance of the parse call, keep that distance while adding the capture step.
6. Verify by hostile swap, not by a large fixture: start the command against a valid discovered file, swap the file to an unbounded stream (a device node such as a zero or null device), and instrument process memory. A bounded reader must refuse or finish; an unbounded one grows without limit.

A stat-then-read revalidation (check size, then read) narrows the window but a swap can land between the two calls, so use it only as defense in depth. Expect the memory growth to happen before any exception the process could catch; recovery by exception handling is not a control here.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Rely on the discovery-time size cap as the bound for the whole command. | The parser re-opened the path in a separate load step without the cap, so a swap to an unbounded stream bypassed it. | A bound travels with the bytes, not with the path. |
| Attempt 2 | Catch the failure as an exception at the command boundary. | Memory grew to the machine limit before any exception; the process was killed externally. | Resource exhaustion from an unbounded read is not catchable; prevent it at the open. |

## Results & Parameters

### Configuration

- Align the bound used by the delegated read with the bound used at discovery; one constant, shared or exported, prevents the two from drifting.
- Size the bound for the largest legitimate artifact, with margin for comments and future fields; the cap exists to bound hostile input, not to limit valid content.
- Where a guard test pins call shapes, extend the guard's accepted pattern for the new additive parameter in the same change, and cite the reason in the test.

### Expected Output

- Under a hostile swap, the command either refuses with a typed error or completes with bounded memory; it never grows without limit.
- The echoed artifact is byte-identical to the validated capture.
- Existing callers of the parser keep their behavior; the new entry point is additive.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A Python serving control-plane CLI | Adversarial input probe of a read-only per-model recipe command; instrumented swap test; fix merged through the normal review workflow | See [notes](bounded-discovery-unbounded-reread-toctou.notes.md) for the reproduction matrix and measurements. |

## References

- [A reader that observes a half-configured artifact refuses its own creator](concurrent-reader-observes-half-configured-artifact.md) — the publish-side twin: make artifacts whole before they are visible.
- [Dangling symlink: contradictory EEXIST vs ENOENT](debugging-dangling-symlink-file-exists-no-such-file.md) — the same re-open family, different failure mode.
- [CLI input-file pre-validation](cli-input-file-prevalidation.md) — bound the input before it reaches the parser.
- [Escape untrusted values at display sinks](security-escape-untrusted-values-in-logs.md) — repr-quote hostile values the command echoes.
