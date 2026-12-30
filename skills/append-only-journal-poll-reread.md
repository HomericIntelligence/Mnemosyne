---
name: append-only-journal-poll-reread
license: BSD-3-Clause
description: "Re-read the current record from an append-only or event-sourced store after each poll or reducer update. Use when a caller keeps a record reference across an asynchronous action, the state owner replaces the record object when it applies an event, the journal shows a terminal state, but the caller still waits for a timeout or reports an uncertain result."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - state-owner
  - append-only-journal
  - event-sourcing
  - polling
  - stale-reference
  - mutable-state
  - reducer
---

# Append-Only Journal Poll Re-Read

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Detect when a polling caller waits on a stale record reference after the state owner replaces that record during event replay. |
| **Outcome** | Successful in the observed case: the worker journal held a completed outcome, but a local reference kept an older null outcome until the stage deadline. Re-reading the owner map by stable ID removed the wait and the false blocked result. |
| **Verification** | verified-local with a controlled fake and a real subprocess fixture. The controlled fake mutated its session object in place and missed the defect; the real fixture rebound the owner map entry and exposed it. |

## When to Use

- A durable journal or event-sourced store rebuilds a lookup map while it applies each event.
- The reducer constructs a new record, mapping value, or dataclass instead of mutating the old object.
- A caller reads one record, starts an asynchronous action, and polls until that record reports a terminal outcome.
- The durable record shows a terminal outcome, but the caller remains in a wait loop until its deadline or returns an uncertain result.
- A test fake passes the polling path by mutating the same dictionary that it returned earlier.

## Verified Workflow

### Quick Reference

```python
record_id = record["id"]
owner.submit(record, payload)

while True:
    current = owner.records[record_id]  # Read the owner map, not an old reference.
    outcome = current.get("outcome")
    if outcome is not None:
        break
    if owner.clock() >= deadline:
        return blocked("deadline")
    owner.poll()
    owner.clock.sleep(0.01)

return finish(current)
```

### Suggested Approach

1. **Inspect the reducer's write semantics.** In an append-only store, the apply
   step often runs `records[key] = new_record`. That operation replaces the map
   value. An earlier local variable still points to the previous record.
2. **Keep the stable logical key across the asynchronous boundary.** Retain the
   record identifier, turn identifier, or session identifier. Do not treat an
   object reference as current durable state.
3. **Re-read after every poll or state transition.** Get the record from the
   owning map or getter immediately before checking terminal fields. The owner
   map is the single current view.
4. **Check the read value on every loop iteration.** Do not check only after
   the action returns or only before the first wait. The terminal update can
   arrive during any poll.
5. **Use the current record for later decisions.** Take the final outcome,
   cleanup state, and result fields from the record read after polling. The
   first snapshot can be stale.
6. **Model replacement in tests.** Use the real reducer or a fake that replaces
   its stored record on each update. A fake that mutates a shared dictionary
   can conceal this defect.
7. **Keep existing exception and deadline behavior.** A re-read changes where
   current state comes from. It does not justify an unbounded wait or removal
   of ownership checks.

### Failure Signature

| Durable journal | Caller local reference | Observed behavior |
| --------------- | ---------------------- | ----------------- |
| Terminal outcome is stored | Old object still has null outcome | Poll loop waits until deadline |
| Reducer replaced the map value | Caller retained the earlier map value | Result says blocked or uncertain despite terminal evidence |
| Fake mutates the same object | Fake and caller share identity | Tests pass while production fails |

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Retain the initial record object | Stored the lookup result in a local variable and looped on `record.get("outcome") is None` around a poll call | Journal apply replaced the map value with a new record; the old object never changed, so the caller waited the full deadline and returned a blocked result | Re-read the current record by stable ID from the owner after each poll |
| Mutate a dictionary in the fake | Used a fake owner that changed the same dictionary in place | The test passed because fake and caller shared identity, but the real fixture rebound the map entry | Make the fake replace the stored record on update, or use the real reducer fixture |
| Trust only the start acknowledgment | Checked the asynchronous action receipt and assumed it represented terminal state | The receipt acknowledged submission, not completion; only the later record held the final outcome | Poll the current owner record for its terminal field and read the final state from that record |

## Results & Parameters

### Store Contract

```python
# Replacement reducer: map value identity can change on every event.
def apply(records: dict[str, dict], event: dict) -> None:
    record = dict(records[event["id"]])
    record.update(event["changes"])
    records[event["id"]] = record

# Polling caller: keep only the key, then re-read the owner map.
current = records[record_id]
if current.get("outcome") is not None:
    return current
```

### Expected Output

- The poll loop stops on the first poll that observes the terminal field.
- The returned outcome and cleanup fields come from the current record.
- The replacement fake fails a caller that holds the old object and passes
  after the caller re-reads the owner map.

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| Local worker stage runner | Real subprocess provider fixture with an append-only worker journal | The journal had `outcome: completed`; the caller still waited on its stale reference until the interaction was corrected to re-read `journal.sessions[session_id]` after each poll. |

## References

- Related: [checkpoint-state-machine-resume.md](./checkpoint-state-machine-resume.md)
- Related: [automation-pola-poll-helper-none-sentinel.md](./automation-pola-poll-helper-none-sentinel.md)
