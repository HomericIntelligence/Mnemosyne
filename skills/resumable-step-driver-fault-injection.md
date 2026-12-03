---
name: resumable-step-driver-fault-injection
description: "Test a resumable multi-step driver (a runner with a ledger, claims, and resume) by injecting faults at each step boundary instead of testing only the happy path. Use when you write or review a runner that records per-step state, resumes after a crash, holds an exclusive claim, or waits on a scheduler; or when a live rehearsal is blocked by queue capacity and you still need failure evidence."
category: testing
date: 2026-12-02
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - fault-injection
  - resumable-driver
  - ledger
  - exclusive-claim
  - resume
  - bounded-wait
  - rehearsal
---

# Resumable Step Driver Fault Injection

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-02 |
| **Objective** | Find the defects of a resumable step runner before a live run finds them. |
| **Outcome** | Four defects found by fault-injection tests that call no scheduler; a live rehearsal could not start because the queue was full. |

A step runner has one happy path and many interrupted paths. Its ledger,
claim, and resume logic only run after something fails, so a happy-path test
never reaches them. Drive each failure on purpose, with a fake step and a
temporary state directory, and assert on the final recorded state and exit
code, not on log text.

## When to Use

- A runner records per-step state (ledger) and can resume or skip done steps.
- A runner takes an exclusive claim (create-exclusive file) so only one run owns a root.
- A step waits on an external system (scheduler, service heartbeat) with a timeout.
- A live rehearsal is queued behind scarce capacity and you need evidence now.

## Verified Workflow

### Quick Reference

Inject one fault per test, with fake steps and a temporary state directory:

| Fault | Assert |
| ------- | ------- |
| Step raises a generic exception | Ledger marks that step `failed`, run exits non-zero, later steps do not run |
| Process dies mid-step (state `running`) | Resume treats `running` as not done and runs it again; it never reports `complete` |
| Ledger holds one failed step | Final verdict is `failed`, not `complete` (verdict derives from all steps, not the last) |
| Empty or truncated ledger file | Resume refuses or starts clean with a message; it does not pass as complete |
| Claim file left by a dead owner on the same node | Next run detects the dead owner and takes over; a live owner is refused |
| Two runs start together | Exactly one wins the exclusive create; the other exits with a clear refusal |
| Wait exceeds its bound | The step fails or degrades after the bound; it never waits without limit |
| Interrupt signal during a wait | The wait stops, the claim is released, the ledger shows an interrupted state |
| Ledger write interrupted | Atomic replace leaves the old record whole, never a half-written file |

### Suggested Approach

1. List the states the ledger can hold (`pending`, `running`, `done`, `failed`, `skipped`). Write one test for each transition that a crash can leave half-done.
2. Derive the run verdict from every step record. A test where one step failed and a later step passed catches a last-step-wins bug.
3. Use fake steps that raise, hang, or return partial output. Do not call the real scheduler or network; patch the submit function and the clock.
4. Check claim handling in both directions: a stale claim of a dead local owner is recovered, a live owner is never stolen.
5. Check that every wait has a bound and a signal path, and that cleanup runs on both.
6. Keep the tests behavior-first: assert state and exit code. Do not assert on usage text or option parsing.
7. When the live rehearsal is blocked by capacity, run these tests as the interim evidence, state that the live run is still pending, and do not count the tests as a rehearsal receipt.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Last-step verdict | The run verdict read only the last step record | One failed middle step still reported `complete` | Fold the verdict over all step records |
| Treat `running` as done | Resume skipped steps whose state was `running` | A killed step looked finished and never ran again | Only `done` and `skipped` count as finished |
| Unbounded wait | A wait loop had no timeout while its job was queued | The run hung until the queue moved | Give each wait a bound and a degraded result |
| Wait for live evidence | Waited for a live run to show failure modes | The queue stayed full for hours | Inject faults in unit tests first |

## Results & Parameters

- Four defects were found and fixed by this method before any live run.
- Each fix has one test that fails without it.
- Parameters: fake steps, a temporary state directory, a patched clock, and a patched submit function.
