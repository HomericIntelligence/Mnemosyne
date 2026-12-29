---
name: state-machine-vocabulary-vs-code-objects
license: BSD-3-Clause
description: "Adjudicate a plan or architecture page whose state-machine vocabulary is not named in the code. Use when an issue mandates state names such as proposed -> active -> superseded while the code realizes the lifecycle as a counter plus durable intent and outcome records, so a reviewer must separate a faithful model reading from an overclaim."
category: documentation
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [state-machine, plan-review, documentation, architecture-doc, model-reading, overclaim, vocabulary, counter, generation, intent-record, outcome-record, replay, uncertain-outcome, code-fidelity]
---

# State-Machine Vocabulary Against Code Objects

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Decide whether a state machine in a plan or architecture page is a faithful model reading of the code or an unsupported claim, and give the evidence for the verdict. |
| **Outcome** | Operational. In one independent issue-plan review, the mandated states `proposed -> active -> superseded` existed nowhere as named objects in the code. The plan attributed the vocabulary to the requirement, mapped each state to a counter with durable intent and outcome records, and required mismatch reporting. The review proved the mapping at a pinned base commit and kept GO with zero required findings. |

## When to Use

- An issue or design requirement mandates named lifecycle states, for example `proposed -> active -> superseded`, and a plan or architecture page must verify the states and transitions against the current code.
- The code realizes the lifecycle with an integer generation or counter and stored transition records, with no enum, literal, or named type for the mandated state names.
- You must decide whether a plan overclaims ("the code has these states") or honestly maps requirement vocabulary onto code mechanics.
- A claimed side path, for example an uncertain outcome, must be proven not to advance the state on replay.
- A documentation page must include a complete state machine, and the reviewer must not raise a false finding on vocabulary that the requirement itself supplies.

## Verified Workflow

### Quick Reference

```bash
# 1. Inventory the mandated state names as named code objects.
grep -nE '"(proposed|active|superseded)"' <cited-module>   # literals, enum members
grep -n 'Literal\[' <cited-module>                          # all closed value sets
# Empty results for a mandated name = requirement vocabulary, not a code object.
# Record that result before you grade the plan.

# 2. Read the code path behind every transition claim.
# 3. For a "does not advance on replay" claim, read the recovery or commit path,
#    not only the outcome record type.
```

### Suggested Approach

1. Separate the two claims in the plan. Claim (a): the requirement mandates the state names. Claim (b): the code realizes the lifecycle. A mismatch between mandated names and code literals is not a false claim by itself.
2. Inventory the code vocabulary first. Search the cited module for each mandated literal, list every closed value set (literals, enums, constants), and find the counter or generation field. Record which mandated names have no named object. A name that occurs only inside an unrelated literal counts as absent.
3. Accept a plan as a faithful model reading only when it does all of these:
   - attributes the state names to the requirement, not to the code;
   - labels the states as candidates to verify against the code and tests at implementation time;
   - maps each state to one concrete mechanism with an anchor: for example, an accepted intent recorded before the first state change carries the proposed value; a completed outcome publishes the new map and makes the next value current; a later accepted and completed mutation makes the next value current while earlier values stay in immutable history;
   - requires the implementer to report any code/document mismatch in the pull-request description.
4. Flag an overclaim as a required finding. An overclaim says that the code names the states or supports a transition without a code path or test anchor, or presents requirement vocabulary as observed code vocabulary.
5. Prove each transition claim on the code path, not only on the type surface. For a side path, read both the write path that records the failure or mismatch and the recovery path that decides how to continue. Confirm that the recovery path persists the mismatch durably and adopts the proposed value only when the stored state already matches it.
6. Cross-check every transition against guards and tests. Find the test that asserts the counter value after a historical sequence and the test or guard that pins each restriction. A transition with no code path or no test is a missing-transition finding.
7. Keep code anchors in the plan and the review record. When the architecture prose must stay at module level, file, symbol, and line evidence stays in the review, not in the page.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| N/A | The direct approach was successful. | N/A | No change was necessary. |

## Results & Parameters

### Configuration

```yaml
vocabulary_source: requirement_text
code_inventory: literals_enums_constants
model_reading_criteria:
  - attributes_names_to_requirement
  - states_marked_as_candidates
  - per_state_mechanism_anchors
  - mismatch_reporting_rule
overclaim_signal: mandated_names_presented_as_code_objects
side_path_check: write_path_plus_recovery_path
replay_check: adopts_proposed_only_when_stored_state_matches
```

### Expected Output

- A recorded list of which mandated state names exist as named code objects (often none), bound to the read revision.
- A per-state anchor map: mandated state, code mechanism, and test or guard.
- Verdict: GO with no finding for an honest disclosed mapping; a required finding for an unacknowledged mapping or an unsupported transition.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Documentation-architecture plan review | Round-1 independent issue-plan review of a lifecycle state-machine page; read-only at a pinned base commit | Mandated states proposed, active, and superseded had no named code objects. The plan mapped them to an integer generation counter, durable intent and outcome records, and an uncertain side path. All anchors proved at the base commit; verdict GO with zero required findings. Support: [notes.md](./state-machine-vocabulary-vs-code-objects.notes.md). |

## References

- [Design document state machine consistency review](documentation-state-machine-consistency-review.md)
- [Iterative plan review with strict rubric](plan-review-strict-rubric-iteration.md)
- [Verify issue and plan premises before acting](planning-verify-issue-premise-before-implementing.md)
