---
name: review-exchange-obsolete-finding-answer-kind
description: "Select the truthful author-response answer kind for a required finding that a head move supposedly made obsolete. Use when: (1) an instruction says a required finding is moot or obsolete and tells the author to answer fix, (2) a shrunk change set removed the finding's file or proposed fix destination while its anchored condition may remain at the bound head, (3) a finding's closure condition lists alternative answer routes, or (4) an author-response event must rebind findings to a new head."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - review-exchange
  - author-response
  - answer-kind
  - obsolete-finding
  - contest
  - closure-condition
  - head-refresh
---

# Review Exchange Obsolete Finding Answer Kind

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Choose an author-response answer kind that the immutable head artifact and the finding's closure condition support, not the prose claim that a finding is obsolete. |
| **Outcome** | Operational. The author publishes a truthful fix or contest, the coordinator receives a recorded deviation when its instruction disagrees with the artifact, and the reviewer can verify every evidence item at the bound head. |

## When to Use

- A coordinator or task instruction says a required finding is moot or obsolete after a head move and tells the author to answer `fix`.
- A scope-narrowing commit removed the finding's proposed remediation file, driver, or test module while the finding's anchored path stays in the change set.
- The reduced exchange state is `awaiting_author` and the head revision differs from the state's bound revision.
- A finding's `closure_condition` names alternative answer routes, including a contest with tradeoff evidence.

## Verified Workflow

### Quick Reference

```text
Read the finding's stored location, impact, evidence, and closure condition
  from the verified state envelope, not from the instruction or thread prose.
Check the anchored condition at the bound head tree:
  git -C <repo> show <head>:<finding-path>   and   git -C <repo> grep -n <token> <head>
Anchored condition absent at head and blamed mechanism gone
  -> answer fix with absence evidence (removal commit, absent object, manifest).
Anchored condition still present at head, proposed remediation vehicle removed
  -> answer contest with the standing tradeoff and the conflicting constraint,
     when the closure condition offers a contest route.
Never publish fix with evidence that states the condition still exists.
Coordinator instruction disagrees -> publish the truthful kind; report the
  deviation with exact commits and paths.
```

### Suggested Approach

1. Verify the finding record first. Extract the latest state carrier from the live forge, verify it, and read each required finding's `location`, `impact`, `evidence`, `closure_condition`, and current `state` from the envelope. Treat a coordinator summary and a thread title as claims.
2. Test the change-set claim against the tree. A path absent from the changed-path manifest is not absent from the head tree. Run `git show <head>:<path>` for the finding's anchored path and a tree grep for the named mechanism. A removal commit can delete the proposed destination module and its test module while the anchored file stays byte-identical to the previous head.
3. Select the answer kind from the artifact and the closure condition:
   - Use `fix` only when the anchored condition, or the mechanism the finding blames, no longer exists at the bound head. Cite the removal commit, the absent object at head, and the diff lens that shows the shrunken change set.
   - When the anchored condition remains but the remediation vehicle is gone, check the closure condition for a contest route. Answer `contest` with the standing tradeoff re-verified at the head and the conflicting constraint (for example, the remediation adds a path outside the declared scope). State which closure arm the answer uses.
   - If the anchored condition remains and the closure condition has no contest route, do not invent an answer kind. Report the blocker and withhold publication.
   - Keep the finding identifier unchanged. Answer every active required finding and, on a changed head, every required finding in a terminal state. A nonblocking finding needs no answer.
4. Build one author-response event against the exact persisted prior state envelope. Set `artifact_binding.revision` to the current head, keep the reviewed-scope digest and the visible-content digest current, set `scope` to the complete current path set, and set `scope_change_reason` when the path set changed. Reduce it and require an accepted result with the round unchanged and phase `awaiting_reviewer`.
5. Render the author-event carrier from the accepted envelope, round-trip it through extraction, publish one COMMENT review with an empty comments list at the current head, and verify the exact readback and provider order.
6. When the instruction named a different answer kind, write the deviation in the handoff report: the instructed kind, the published kind, the immutable evidence that decides it, and the finding identity. Do not edit the instruction record or the finding.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | ------------- | --------------- |
| 1 | Follow the "obsolete, answer fix" instruction without re-reading the finding record | The finding's anchored file was still in the change set and byte-identical, so a fix claim would contradict its own evidence and the reviewer would keep the finding open | Read the stored finding location, impact, and closure condition before selecting the answer kind |
| 2 | Treat "removed from the change set" as "absent at head" | The scope-narrowing removed the proposed remediation module and its test loader, but the finding's anchored heredoc stayed in place | An absent remediation vehicle is not an absent finding subject; check `git show <head>:<path>` and tree grep |
| 3 | Reuse a pre-protocol thread reply as the answer | A thread reply recorded the tradeoff as prose only; the exchange requires a structured response for each required finding | Encode the tradeoff as structured `contest` evidence in the author-response event |
| 4 | Ask the reviewer to accept a fix that lists the remaining condition | The evidence list stated that the anchored block still exists without tool coverage | A `fix` answer must assert closure; use the closure condition's contest route and let the reviewer accept or counter it |

## Results & Parameters

### Configuration

```text
finding.location (from verified state envelope)       -> anchored path to check
git show <head>:<anchored-path>                        -> subject present or absent at head
git show <head>:<proposed-remediation-path>            -> remediation vehicle present or absent
git diff --name-only <merge-base>...<head>             -> live change-set paths
changed-path manifest digest from strict evidence      -> scope binding and scope_change_reason
closure_condition arms                                 -> allowed answer kinds for this finding
```

### Expected Output

- A reduced author-response state with `phase=awaiting_reviewer`, the same `round`, and the expected finding states: `answered_fix` for a truly removed cause, `contested` when the closure's contest arm applies.
- One COMMENT author-event review bound to the current head with an exact readback and carrier order.
- A handoff deviation record when the instruction named a different answer kind: instructed kind, published kind, evidence, and finding identity.

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| Pull-request review exchange (v2 carriers) | Round-1 author response after a head move made a major finding obsolete by removal and a minor finding only partly obsolete | [notes](review-exchange-obsolete-finding-answer-kind.notes.md) |

## References

- [review-exchange-head-refresh-carrier-repair](review-exchange-head-refresh-carrier-repair.md) — carrier extraction, digest recomputation, and author-response refresh mechanics.
- [author-response-provable-authority-binding](author-response-provable-authority-binding.md) — choosing one closure arm and binding provable evidence for an author response.
- [review-author-reviewer-role-separation](review-author-reviewer-role-separation.md) — role separation for the author and reviewer sides of a review exchange.
