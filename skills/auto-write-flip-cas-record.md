---
name: auto-write-flip-cas-record
description: "Assign one writer contract to a generation-numbered record that has two writer classes: an auto-write at start and an explicit flip operation. Use when a component needs a single activation record written by the service itself for a first instance and by a flip verb for later hand-overs."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [cas, compare-and-swap, generation, record, flip, first-release, writer-contract, active-record]
---

# Auto-Write and Flip for a Generation-CAS Record

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-30 |
| **Objective** | Keep the writers of one generation-numbered record from fighting over it when a service auto-writes the record at start and a separate flip verb later publishes a new record. |
| **Outcome** | One writer contract: the service writes only when the record is absent, the flip verb reads the current generation at flip time, and the loser of a CAS race refuses instead of retrying. |

## When to Use

- A service needs a single "active" record that it writes itself at start for a first or absent case, and that a separate flip verb rewrites later.
- A record has two writer classes and `publish_cas`-style claims, exclusive creates, and atomic renames.
- You need the first release plus the later flip to converge without one writer overwriting the other.

## Verified Workflow

### Quick Reference

```text
Auto-write (start):  if the record is absent -> publish with expected=None
Flip verb (flip):    record = read(); expected = record.generation
                     probe the target; publish with expected; refuse on conflict
```

### Suggested Approach

1. Give the record one writer for flips and one for first-release creation. The service auto-writes at start and never overwrites an existing record. The flip verb is the only operation that flips authority.
2. The service auto-write must pass `expected=None` — the first publish converts an absent or generationless record — and must write only when the record is absent. A service that blindly overwrites the record at every start makes every later flip fail its CAS.
3. The flip verb must read the current record and its generation at flip time, probe the target through its own health check, and publish with that `expected`. It must refuse the flip — never retry in a loop — when the CAS loses a race. The refusal names the conflict and the caller re-reads and re-runs.
4. Readers must tolerate an absent, torn, or stale record. An unreadable record is "not active", never a fatal error. Both writers use the same claim-and-check path: one writer per generation. Readers ignore unknown fields so later writers can add fields.
5. A flip is the authority switch. The record names the active identity; it never reports a state that the code does not enforce. The flip records where the old holder ran (`previous_slot` or an equivalent identity) so a later retire step knows which holder to stop.
6. Both paths write through the same atomic publish path so the two never race silently: one `O_EXCL` claim per expected generation, a generation check before the rename, and an atomic replace.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Blind auto-write at start | The service published its record on every start, with `expected=None`. | The CAS failed for every flip after the new record existed. The flip never succeeded and the release stalled. | The auto-write must happen only when the record is absent or generationless; the flip reads the generation at flip time and publishes with that `expected`. |
| Retry loop on a CAS race | The flip verb retried the read-and-publish cycle after every conflict. | The flip raced itself forever; the CAS loser never reported the conflict, so the caller could not see the stale record. | Refuse on conflict with a typed error that names the current holder and the race; the caller re-reads and re-runs the command. |
| Both writers hardcode `expected=None` | The service and the flip verb both used `expected=None`. | The flip verb only succeeded when the record was absent. The first release appeared to work and every later flip failed. | The flip reads `generation` from the record it just read and passes it as `expected`. The auto-write is the only path allowed `expected=None`. |
| Skip the health check, write the record at start blindly | The service published its record without a probe. | The record named a holder that never served; clients reached a dead operator and reported silence instead of an answer. | The flip probes the target through its own health check (fresh heartbeat, live process) before publishing; the record is the switch, not the probe. |

## Results & Parameters

- Contract: the auto-write publishes `expected=None` only when the record is absent or generationless; the flip publishes with the generation read at flip time; the loser of a race refuses and reports; readers tolerate absence and torn reads.
- Correctness: one `O_EXCL` claim per expected generation, one generation check before the rename, atomic replace, readable record for the next flip.
- Failure surface: a refused flip is the visible outcome; a conflict is the only post-publish failure, and it is reported, not hidden.
