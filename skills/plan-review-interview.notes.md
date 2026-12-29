# Notes: plan-review-interview

Supporting evidence for the 1.2.0 amendment. Identifiers are generalized.

## Prior entry provenance

The original 2025-12-30 entry recorded one planning interview with 11 batched topics,
11 captured decisions, 6 updated issues, and 4 new issues. Its batching and traceability rules
remain in the current workflow. Its comment-only issue-update rule is superseded by the
requirements-authority rule in the main entry.

## Source shape

- A planning task covered seven open issues. Six carried a plan-review NO-GO verdict label; one
  already carried plan-GO and was left unchanged.
- Each rejected issue had a canonical plan comment and a prior review comment. Several blockers
  needed owner scope or requirements choices that a planner could not supply from the tree.
- A grouped owner interview resolved the choices. The owner answers were recorded in each issue
  body together with updated requirements and acceptance criteria; several issues carried a dated
  decision section.
- All six rejected issues and the new linked successor received fresh independent review
  verdicts and reached plan-GO. No implementation branch, commit, or pull request was created.

## Decision examples (generalized)

- **Scope split:** Keep typed diagnostics and error reporting in the original issue. Move
  cross-consumer credential rotation and production recovery to a new linked successor. Assign
  adjacent cache recovery to an existing sibling issue. State each boundary in the bodies and keep
  the existing sibling untouched.
- **Owner reframe and override:** Replace an obsolete refusal request with a verified handoff
  audit receipt. The owner explicitly required all-or-nothing handoff plus receipt, or exact
  rollback across the durable record, current pointer, and receipt. This overrode a planner or
  reviewer preference for an uncertain result. Review rounds rejected plans that relied on a
  generic exclusive guard as mutual exclusion, lacked predecessor evidence for rollback, lacked a
  distinct cleanup-durability-unknown state, or omitted policy for a newly introduced directory.
  The plan reached GO after defining a compare-and-swap generation protocol, immutable predecessor
  evidence, explicit recovery states, guard ordering, and flat state files under the existing
  protected parent.
- **Expired release target:** Retarget a release gate from a missed target to the current release
  line. Record the miss as fact and remove expired waiver authority. Plan against the current
  release entry point; do not restore deleted per-release trees.
- **Retired documentation target:** Map the inventory items of a deleted page to current owner
  pages, retire the obsolete exact-source checker, and do not restore the deleted page. Keep one
  canonical issue over an overlapping duplicate and do not edit the duplicate.
- **Epic closure:** Make all children of a tracking epic closure blockers. Each child has an
  independent plan and implementation pull request; an epic-level implementation pull request is
  prohibited.

## Independent review evidence

- Each of the six rejected issues received a fresh independent review after its body and plan
  changed. Live issue timestamps show the plan-GO label change after the GO review comment,
  usually within seconds to a few minutes.
- The new successor went through four review rounds: three NO-GO rounds on safety, recovery, and
  test-inventory gaps, then GO. Its verdict label changed after the GO round.
- One issue needed two review rounds. Round 1 rejected the plan because it introduced a test
  module absent from the repository test inventory. Round 2 placed the behavior checks in an
  existing inventoried test module and reached GO.
- The atomic handoff issue needed four review rounds after the owner override. The first plan
  after the override left a race that could strand a live effect without a receipt, left replay
  identity ambiguous, and treated an observed state as proof of durable cleanup. Later rounds
  closed rollback and guard-order gaps, then closed a protected-directory gap, before GO.
- The rejected plans failed for concrete reasons: a guard that authorized writes but did not
  serialize writers, missing predecessor evidence that made the promised rollback impossible, a
  test module the repository inventory would reject, and nested state directories with no defined
  mode or durable-creation contract.

## Boundaries and limits

- The reusable rules are: classify the blocker, ask the owner only for material choices, record
  decisions and requirement changes in the issue body, move deferred scope to a linked successor
  with its own plan and review, and flip the verdict only after a fresh independent GO.
- The exact repository label names, review tooling, and number of rounds depend on the workflow.
- The issue body was the requirements authority in this workflow. If a repository stores
  canonical requirements in another record, write the dated decision there and keep issue text and
  plans bound to it.
