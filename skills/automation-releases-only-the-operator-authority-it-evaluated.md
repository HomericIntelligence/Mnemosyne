---
name: automation-releases-only-the-operator-authority-it-evaluated
description: "Let an automated policy path release an operator authority record only when the stored record still matches the record the decision evaluated. Use when an autoscaler, scheduler, or demand controller lifts a manual hold, fixed target, or override; when an operator may replace the record between evaluation and apply; or when a gate reads a stale status projection."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [authority-record, concurrency, autoscaling, demand-start, operator-override, revision-keyed, conditional-release, race-condition, serving, desired-state]
---

# Automation Releases Only the Operator Authority It Evaluated

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Let an automated policy path apply a change that consumes an operator authority record without deleting a replacement record and without stalling the automated path. |
| **Outcome** | Operational. The automated path releases only the exact authority record its decision evaluated. Every other record survives. The resource returns to automatic management after the release. |

## When to Use

Use this skill when these conditions apply:

- An autoscaler, demand controller, or scheduler acts on a pool or resource
  that an operator authority record pins (a manual hold, a fixed target, or an
  override), and the automatic behavior must resume once the hold is consumed.
- A gate must decide which manual record shapes an automated path may act on,
  and the wrong choice either deletes operator control or silently disables
  the documented automatic behavior.
- An operator may replace the authority record between the decision's
  evaluation and its apply, and the apply path must not delete the replacement.
- A status projection can be one reconcile stale, and admission must not trust
  it alone.

Do not use this entry for a time-stale human decision; use
[recorded-decisions-age-revalidate-before-execution](recorded-decisions-age-revalidate-before-execution.md)
for that decision. Do not use it for a record-less entity; use
[serving-implicit-zero-capacity-pool](serving-implicit-zero-capacity-pool.md)
for the record-less demand-start shape.

## Verified Workflow

### Quick Reference

```text
1. Admit from a fresh read of the authority record. A stale status projection
   never admits alone, and a missing projection key never reads as "unowned".
2. Apply the primary state change first; touch the authority record second.
3. Release is conditional: re-read the record just before the release and
   clear it only if it still matches the evaluated authority — same revision
   identifier, same admitted shape, no live end.
4. Keep every non-matching record: a replacement, a different shape, or a
   different target.
5. Scope the release mode to the admitted decision. Every other decision
   preserves the record untouched.
6. A vetoed or superseded decision keeps the record intact.
7. Do not reorder the two writes. A crash between them must leave the safe
   repair state; document the window instead.
```

### Suggested Approach

1. **Read the record contract before the gate.** Establish the revision key
   that binds the record to the desired-state write that created it, the shape
   fields (for example a replica target), the end or expiry semantics (an
   optional companion file keyed by the record's operation identifier), and
   the repair state for an invalid or mismatched record. The record model,
   not the file name, is the contract.

2. **Gate the admitted shape, not "any record".** A gate that blocks every
   manual record silently disables the documented automatic behavior; a gate
   that admits every record silently deletes operator control. Encode which
   shapes the automated path may act on — for example an untimed manual zero —
   and keep every other shape blocking. Name both failure directions in the
   gate comment.

3. **Re-read at admission.** The status projection can be one reconcile
   stale. Re-read the record from storage and confirm the admitted shape still
   holds before the pool enters evaluation. The evaluation pass then acts on
   the shape it admitted. A missing projection key must trigger the re-read;
   it must never read as "unowned".

4. **Order the writes: primary first, authority record second.** The
   generation or claim mechanism that protects the primary file does not
   protect the authority record file; the revision check is the guard for the
   record. The existing safe ordering is deliberate: a crash between the two
   writes leaves a record that no longer matches the desired state, which the
   system already reports as a repair state.

5. **Make the release conditional.** Re-read the record after the primary
   write. Clear it only if the revision identifier, the admitted shape, and
   the absence of a live end all still match the evaluated authority. A
   replacement written at the same moment carries a newer revision identifier
   and fails the condition, so operator authority survives. A record with a
   different shape or a different target also survives.

6. **Preserve the crash ordering.** Do not reorder the two writes to close
   the microsecond window between the release re-read and the record unlink.
   That window matches the pre-existing record-preservation exposure
   (read-then-write on the record file) and self-heals on the next pass.
   Reordering trades a documented safe state for an undocumented unsafe one.
   Record the window in the change record.

7. **Test the decision branches, not the wiring.** Cover: the admitted shape
   demand-starts and consumes the record; timed, positive, and invalid shapes
   keep blocking; a replacement record written during the pass survives and
   the decision reports superseded; a vetoed start keeps the record; after the
   release the pool reports no authority and automatic management resumes.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | --------------- | -------------- | ---------------- |
| Attempt 1 | A fixed-target change made every manual record block the automated path, including the untimed manual zero. | The documented demand-start contract regressed: an in-service pool scaled to zero by a manual command could never start on demand, and the block was unintentional. | Encode the admitted exception shape explicitly in the gate; keep every other shape blocking. A block-everything gate hides a contract regression. |
| Attempt 2 (design) | Rebind the evaluated record to the post-start target instead of releasing it, so the record always matches the desired revision. | The resource stays owned: the consumed hold becomes a permanent fixed target, and automatic management never resumes. | Release returns ownership to automatic management; rebind keeps it. Choose release when the automatic behavior is the documented contract. |

## Results & Parameters

### Decision Table

| Situation | Required result |
| --------- | --------------- |
| Fresh read confirms the admitted shape (untimed manual zero), fresh demand exists, no other skip | Admit to evaluation; the up-decision releases the record at apply; the pool returns to automatic management |
| Timed target, unexpired | Keep blocking; the verdict names the fixed target |
| Positive fixed target | Keep fixed; operator-wins |
| Invalid or stale record (repair state) | Keep blocking |
| Paused, blocked, drained, or restarting pool | Keep blocking via the skip layer |
| Vetoed start (cooldown or hourly limit) | Keep the record; report the veto |
| Record replaced during the pass | Decision reports superseded; the replacement survives |
| Crash between the primary write and the record release | Safe repair state; the operator retry or the next pass resolves it |

### Expected Output

- The admitted-shape pool starts on demand and reports no authority record
  afterward.
- Timed, positive, invalid, and skipped shapes keep their verdicts and
  records.
- A replacement record written during the pass survives; the decision reports
  superseded.
- A vetoed start leaves the record intact.
- Targeted test suites pass: the new behavior tests are red before the change
  and green after; existing guard tests pass unchanged.

## Verified On

| Project | Context | Details |
| --------- | --------------- | --------------- |
| Private model-serving control plane | An untimed manual scale-to-zero must demand-start again after a fixed-target change regressed it | Targeted supervisor and pool suites green (red before, green after); independent review GO; CI green; merged to the default branch. [notes](automation-releases-only-the-operator-authority-it-evaluated.notes.md) |

## References

- [serving-implicit-zero-capacity-pool](serving-implicit-zero-capacity-pool.md):
  the record-less sibling case. An implicit pool demand-starts with no
  record; that entry's "real record wins" rule is the ownership model this
  entry's release mechanism restores after a consumed hold.
- [recorded-decisions-age-revalidate-before-execution](recorded-decisions-age-revalidate-before-execution.md):
  the time-based staleness check for recorded decisions. This entry adds the
  concurrency guard — a revision-keyed release for automated paths that act
  while operators write.