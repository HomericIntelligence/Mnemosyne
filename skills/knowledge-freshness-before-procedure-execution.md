---
name: knowledge-freshness-before-procedure-execution
description: "A local knowledge checkout is a snapshot, and a procedure inside it can be amended upstream in a way that changes a core action. Compare the checkout against the default branch, or use a freshness-reporting resolver, before you follow a procedure for a state-changing operation; when freshness cannot be verified, treat high-impact steps as potentially stale and check them against the current upstream text. Use when: (1) you retrieved a procedure from a local knowledge copy for a state-changing operation, (2) the checkout has not been refreshed or a resolver reports a freshness limit, (3) the procedure includes a manual or destructive step."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [knowledge-checkout, freshness, supersession, procedure-execution, guidance-currency, deviation-disclosure]
---

# Knowledge Freshness Before Procedure Execution

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Follow the current rule, not a superseded copy of it, when a state-changing operation depends on a retrieved procedure. |
| **Outcome** | Operational. A retirement procedure was followed for a production record removal from a knowledge copy that lagged the default branch. Upstream had merged an amendment that forbade one manual action the older version permitted. The executor performed the superseded action and disclosed the deviation afterwards. A currency check before execution would have surfaced the amendment first. |

## When to Use

- You retrieved a procedure from a local knowledge checkout for a state-changing
  or hard-to-reverse operation.
- The checkout has not been refreshed in a while, or the freshness-reporting
  resolver timed out or reported that freshness could not be verified.
- The procedure includes a manual or destructive step — record removal, a
  forced operation, a hand replacement — the kind of step an amendment forbids
  or guards.
- Do not use this entry for the decision's premises: a recorded or approved
  decision ages against live world state and needs its own re-verification
  (see [recorded-decisions-age-revalidate-before-execution](recorded-decisions-age-revalidate-before-execution.md)).
  This entry covers the currency of the guidance text itself. Both checks can
  apply to one operation.

## Verified Workflow

### Quick Reference

```bash
# Establish the copy's currency before the state-changing step:
git -C <knowledge-checkout> rev-list --count HEAD..origin/<default-branch>
# 0  -> the copy is current; follow it.
# >0 -> the procedure text may be superseded. Diff the specific entry
#       before you act on a high-impact step:
git -C <knowledge-checkout> diff HEAD..origin/<default-branch> -- skills/<entry>.md
```

In a checkout shared by several lanes, pin the comparison to a forge-API
revision instead of an ambient remote-tracking ref; ambient refs can regress
between reads (see
[shared-checkout-unstable-ref-reads](shared-checkout-unstable-ref-reads.md)).

### Suggested Approach

1. Before you execute a retrieved procedure for a state-changing operation,
   establish the checkout's currency: a freshness-reporting resolver, or a
   comparison of the local revision with the default branch.
2. Record the currency state you verified — the revisions compared and any
   freshness limit — in the operation's record. A resolver timeout is not a
   currency result; it is an unknown.
3. If the copy lags, diff the specific procedure entry (and its notes
   companion) against the default branch before you act. Read the amendment
   delta, not only the version number: an amendment can forbid, guard, or
   reorder a core action.
4. If the delta changes a core action, follow the current version: refresh the
   copy or execute the amended step. Do not execute the superseded step
   because it is already in your context.
5. If freshness cannot be verified, treat the procedure's high-impact steps as
   potentially stale. Check them against the current upstream text through
   another authorized route — a forge API read, a refreshed clone — or perform
   the operation only with the owner's explicit awareness that the guidance
   may be superseded.
6. If you already executed on a superseded copy, disclose the deviation
   immediately and completely: the superseded rule, the current rule, the
   action already taken, and the recovery options. Do not present the
   deviation as compliance, and do not let the owner discover it from a later
   audit.
7. Keep the check at the point of execution. A procedure retrieved hours
   earlier for a read-only assessment can be superseded by the time you act;
   re-check before the state-changing step, not only at retrieval.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Follow the retrieved procedure without a currency check | A retirement procedure was followed for a production record removal; the executor treated the local copy as authoritative | Upstream had merged an amendment that forbade one of the manual actions the old version permitted. The copy lagged the default branch by more than one hundred commits, and nothing in the file signaled its supersession | A knowledge copy looks authoritative; its own text does not reveal that it is stale. Currency is a separate check from retrieval. |
| Read a resolver timeout as currency | The freshness resolver timed out during retrieval; the copy was treated as current because no error stopped the work | The timeout hid a large revision gap. The amendment changed a core action, so the superseded step was executed | A freshness limit is not a currency result. When the resolver cannot verify, verify through another route before a high-impact step, or record the unknown and raise it. |

## Results & Parameters

### Configuration

| Parameter | Value | Meaning |
| --------- | ----- | ------- |
| currency check | `rev-list --count HEAD..origin/<default>` plus a per-entry diff | Two steps: how far the copy lags, and whether the delta touches this procedure |
| shared-checkout pin | forge-API revision, not an ambient ref | Ambient refs can regress between reads in a multi-lane store |
| freshness limit handling | treat as unknown; re-check high-impact steps | A resolver timeout is not a pass |
| deviation disclosure | superseded rule, current rule, action taken, recovery options | The minimum honest report after execution on a stale copy |

### Expected Output

- The currency check names the compared revisions, so the state is evidence,
  not assumption.
- A procedure followed after the check names the currency state in the
  operation's record.
- A disclosed deviation states the superseded rule and the current rule, so
  the owner can decide on the corrected framing.

## References

- [recorded-decisions-age-revalidate-before-execution](recorded-decisions-age-revalidate-before-execution.md)
  — the companion check: a decision's premises age against live state.
- [shared-checkout-unstable-ref-reads](shared-checkout-unstable-ref-reads.md)
  — pinning reads in a multi-lane checkout store.
- [supporting notes](knowledge-freshness-before-procedure-execution.notes.md)
  — discovery mechanics and the excluded duplicate candidates.