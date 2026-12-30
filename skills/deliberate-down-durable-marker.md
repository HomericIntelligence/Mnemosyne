---
name: deliberate-down-durable-marker
description: "Distinguish a deliberate down from a cold lane for a bring-up or re-arm component that submits a replacement job. Use when a service must never resurrect a component that an operator deliberately stopped, while still bringing a fresh lane up from nothing, and the only evidence is that the record is absent."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [bring-up, supervisor, marker, deliberate-down, cold-start, state-machine]
---

# Deliberate Down vs Cold Lane: A Durable Marker, Not an Absence of Evidence

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Prove that a cold-start bring-up submits its job while a deliberate down stays down. |
| **Outcome** | Successful. One session changed a bring-up component so that it acts on an empty lane and refuses a deliberate down, using a durable down marker rather than the absence of the receipt, and added a regression test. Focused tests passed; CI is pending. |

A bring-up component (a keeper, a supervisor, a re-arm loop) reads the absence of
the record as "the component is gone". That absence is shared by two unrelated
states: an operator deliberately stopped the component, and nothing ever ran.
The first must not be undone by the second. Absence of evidence cannot carry
that distinction, so a durable marker must.

## When to Use

- A component that re-submits a job (a keeper, supervisor, or re-arm loop) must
  distinguish "the operator stopped it" from "nothing ever ran here".
- The component's only input is the absence of the record.
- A deliberate down is recorded somewhere, usually by moving the record aside.
- A first-install or empty-lane case must submit the replacement.

## Verified Workflow

### Quick Reference

```text
record present + live job  -> healthy: stay idle
record present + dead job  -> grace clock, then act
record absent + marker     -> deliberate down: REFUSE (no action)
record absent + no marker  -> cold lane: act (submit the replacement)
```

A durable down marker is a file created by the retirement path, not a log
line. It has an exact, stable name beside the record it retires. The bring-up
condition reads it, not the absence of the record.

### Suggested Approach

1. **Find the retirement path.** A deliberate down is usually a record moved
   aside (for example `current.json` → `current.json.down`) alongside the
   receipt it withdraws. Confirm that path; it is the marker's source.
2. **Define the marker explicitly.** Read the marker only at the
   no-record branch of the bring-up decision. Do not infer deliberate down
   from the absence of the receipt, from the empty log, or from the absence of
   a keeper state file.
3. **Add the marker to the state decision.** If the marker is present and the
   component has no own submission and no pending retry, return without
   acting. If the marker is absent, fall through to the normal act path
   (live-job recheck, credential gate, submit, audit).
4. **Ship both branches with a regression test.** An empty lane with no marker
   submits the replacement; a deliberate down with the marker refuses. Test
   both sides. An empty-lane test that asserts the guard still holds without a
   marker will fail after the fix and must be rewritten to write the marker.
5. **Keep the rest of the decision unchanged.** A live job still defers the
   submission. A recorded own submission still follows the interval and
   backoff rules. The marker changes only the no-record-no-submission branch.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Absence of receipt = deliberate down | Rely on the missing record and no own submission to mean a human stopped it | A cold start never produces a record, so the bring-up component never acts and the gateway never comes up | An empty lane distinguishes itself only by the absence of a marker |
| Absence of receipt = cold start | Act whenever the receipt is absent | A deliberate down is then undone by the very first pass of the bring-up component | Absence of evidence is not a proof of either state; a marker is |
| Keep the old guard and assert the empty lane submits | Reuse the old empty-lane test for the cold-start proof | The old test asserted that an empty lane does not act, so it did not test the desired cold-start behavior | The deliberate-down test must carry the marker; a new test asserts the cold-start action |

## Results & Parameters

### Configuration

```yaml
marker: "<record>.down"        # name beside the retired record, defined by the retirement path
guard: "marker present and no own submission and no pending retry"
act: "marker absent and no own submission and no pending retry -> submit"
```

### Expected Output

- A cold lane with no marker: the bring-up component submits exactly one
  replacement and records the submission.
- A deliberate down with the marker: no submission, no observation, no audit.
- A live job: deferred submission (unchanged).

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Local implementation session | Empty-lane bring-up of a service gateway with a fake scheduler and fake backend | Focused tests passed (empty lane, deliberate down, both branches); CI is pending. |
