---
name: verify-cited-commit-attribution
description: "Verify a claim that a named commit or pull request removed, introduced, changed, or deployed an artifact by reading that commit's own diff. Use when a plan, issue, audit, review comment, or document attributes a change to a specific commit or PR; when the end state matches at the verification base and only the attribution is in doubt; when the cited change is a promotion, release, deployment, or merge-snapshot commit that can deliver state authored earlier; or when a review must classify an imprecise attribution or choose wording for a durable record."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - commit-attribution
  - evidence-verification
  - provenance
  - git-show
  - git-log-follow
  - claim-verification
  - plan-review
  - issue-review
  - source-vs-promotion
---

# Verify a Cited Commit Attribution

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Confirm or refute a claim that a named commit or pull request made a change before you accept the claim as evidence, publish it in a durable record, or close a review finding. |
| **Outcome** | Successful. A plan attributed the removal of policy entries to a production promotion commit. The promotion commit's diff to the policy file added only an unrelated metadata field; an earlier commit made the removal. The end-state claim was true. The review kept the true premise and reported the wrong attribution as a non-blocking finding with the authoring commit as evidence. |

An end-state claim ("the artifact has this state at base") and an attribution claim ("commit C changed
the artifact") are different claims. The end state can be true while the cited commit did not make
the change. A promotion, release, deployment, or merge-snapshot commit delivers a state that an
earlier commit can have authored. Check the cited commit's own diff before you treat the citation as
proof.

## When to Use

- A plan, issue, audit, review comment, or document claims that a named commit or pull request
  removed, introduced, changed, added, fixed, or deployed a value, entry, file, symbol, or behavior.
- The end state matches at the verification base, the cited commit resolves, and the title or date
  fits the story, so only the attribution is still open.
- The cited change is a promotion, release, deployment, or merge-snapshot commit.
- A review must classify an attribution error: does the wrong citation change the selected change,
  or is it a blemish in the evidence text?
- You will write the attribution into a durable record such as documentation, a decision record, or
  a finalized plan.

## Verified Workflow

### Quick Reference

```bash
# 1. Verify the end state at the bound base, then read the cited commit's own diff.
git show <base>:<named-path>                  # state at the verification base
git show <cited-sha> -- <named-path>          # change that the cited commit made

# 2. If the cited diff does not contain the claimed change, find the authoring commit.
git log --follow --oneline -- <named-path>    # path history, across renames
git log -S '<value-or-symbol>' --oneline -- <named-path>
git show <candidate-sha> -- <named-path>

# 3. Show the state immediately before a candidate change.
git show <candidate-sha>^:<named-path>
```

### Suggested Approach

1. **Split the claim into two parts.** Verify the end-state claim at the bound base first. Then
   verify the attribution claim by reading the diff of the cited commit. Do not let a true end
   state stand in for attribution proof.
2. **Read the diff, not the metadata.** Use `git show <cited-sha> -- <path>` for a file-scoped
   claim, or `git show <cited-sha>` for a symbol. A resolved SHA, a matching date, a matching PR
   title, and the correct end state do not prove that the cited commit made the change.
3. **If the cited diff does not contain the change, find the authoring commit.** `git log --follow`
   follows renames on the path. `git log -S '<value>'` finds the commit that added or removed the
   value. Name two separate commits when they differ:
   - the **authoring commit** edits the tracked artifact between two states;
   - the **promotion, release, or deployment commit** delivers an already-authored state to a
     running system. Its own diff to the artifact can contain only unrelated metadata.
4. **Classify the finding or text decision by impact.**
   - End state true and the deliverable wording accurate in delivery terms (for example "present
     in production since this release"): keep the substantive content. Record the wrong citation
     as a non-blocking blemish with the authoring commit as evidence, or ask to correct the
     citation.
   - A durable record would state the wrong commit as the author of the change: require the
     correction before that text lands.
   - End state also false: the underlying premise fails. Re-scope the work against current
     evidence.
5. **Write both facts separately when they differ.** For example: "the authoring commit changed
   the source; the promotion deployed it on <date>". Do not carry a promotion or deployment commit
   as the remover or introducer.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Trust the promotion commit as the actor because the end state and the date agree | The plan named a production promotion commit merged the day before the incident as the commit that removed the policy entries; the policy file at base held only the surviving entry | The promotion commit's diff to the policy file added only one unrelated trust-configuration field. It made no entry removal. | Matching end state, date, and title do not prove attribution. Read the diff of the cited commit for the named path. |
| Treat the false citation as making the whole fact false | Considered whether the verified fact should fail because the cited commit was not the author | The end state was true at base, and the selected change did not depend on the citation | Separate end-state truth from attribution truth. Keep the true premise and report the wrong citation by its impact. |
| Phrase the documentation from the promotion event | Considered crediting the production promotion with the removal in the corrected documentation | The source policy change predated the promotion by about two weeks. The promotion deployed the already-changed state. | Find the authoring commit with `git log --follow` on the path. Name authoring and deployment separately. |

## Results & Parameters

### Configuration

```bash
# Attribution checks for a claimed change
git show <base>:<path>                    # end state at the verification base
git show <cited-sha> -- <path>            # did the cited commit change it?
git log --follow --oneline -- <path>      # authoring history across renames
git log -S '<value>' --oneline -- <path>  # commit that added or removed the value
git show <candidate-sha>^:<path>          # state just before a candidate change
```

| Claim part | Question | Evidence command |
| ----------- | -------- | ---------------- |
| End state | Is the claimed state true at the verification base? | `git show <base>:<path>` or a grep at base |
| Attribution | Does the cited commit's diff contain the claimed change? | `git show <cited-sha> -- <path>` |
| Authoring commit | If not, which commit edited the artifact? | `git log --follow -- <path>` or `git log -S '<value>' -- <path>` |
| Delivery timing | When did the state reach the running system? | release, promotion, or deployment record |

### Expected Output

- Two independent results: end-state truth at the bound base, and attribution truth for the cited
  commit.
- If the attribution is false: the authoring commit and the promotion or deployment commit, named
  separately with the evidence that separated them.
- A finding disposition: non-blocking blemish when the deliverable stays accurate; required
  correction when a durable record would state the wrong commit as the author.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A model-serving control-plane repository | Independent plan review; a policy configuration file changed before a production promotion | The plan attributed a policy-entry removal to a production promotion commit merged the day before the incident. The cited commit's diff to the policy file added only an unrelated trust-configuration field. Path history found the earlier authoring commit. The review kept the true end-state claim and filed a non-blocking finding with the authoring commit as evidence. See [notes](../skills/verify-cited-commit-attribution.notes.md). |

## References

- [audit-remediation-verify-evidence-before-planning](audit-remediation-verify-evidence-before-planning.md) — verify cited audit claims and attribute diffs to the correct base.
- [review-exchange-epoch-token-classification](review-exchange-epoch-token-classification.md) — bind file and line pins to the correct measurement base.
- [blocked-probe-pinned-evidence-substitution](blocked-probe-pinned-evidence-substitution.md) — configuration history as probe evidence.
- [planning-verify-issue-premise-before-implementing](planning-verify-issue-premise-before-implementing.md) — verify issue and plan premises against authoritative sources.
