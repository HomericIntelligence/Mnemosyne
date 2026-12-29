---
name: review-exchange-issue-plan-closure-reverification
license: BSD-3-Clause
description: "Re-verify answered required findings in an issue-plan review exchange round against the plan's recorded evidence base and the previous carrier revision before you resolve findings and publish the next reviewer assessment. Use when: (1) a plan carrier changed after required findings received fix responses, (2) claimed fix counts or evidence must be re-derived from the requirement source and the cited change diff instead of adopted from the author or an earlier round, (3) an accepted adjudication must stay verbatim and the correction must stay inside the finding locations, (4) a helper-derived carrier must be inspected and prepared without import shadowing, or (5) the reviewer assessment must be published and verified with an exact readback."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [review-exchange, issue-plan, reviewer-assessment, closure-verification, re-derivation, digest, edit-history, carrier, readback]
---

# Review Exchange Issue-Plan Closure Re-verification

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Decide each answered required finding in an issue-plan review round from independently re-derived evidence, confirm the plan correction is scoped and preserves accepted content, then publish the next reviewer assessment through the exchange helpers. |
| **Outcome** | Operational. Two claimed closures were re-derived from the requirement source and the cited change diff at the recorded base, the visible delta against the previous carrier revision stayed inside the two finding locations, and the prepared round-2 assessment was re-prepared byte-identically and verified after publication. |

## When to Use

- A plan carrier in an issue-plan review exchange changed after required findings received `fix` responses, and the state returns to a reviewer assessment.
- An author response supplies derived counts, membership claims, or line references that must hold for a closure condition to pass.
- You must prove that the correction changes only the finding locations and that an accepted deviation or adjudicated section is retained verbatim.
- You need the previous carrier revision, but you hold only the current forge body.
- You will prepare and publish a reviewer assessment event with the exchange helpers and must avoid a false carrier diagnostic.

Do not use this skill to author the plan or the author response. This is the reviewer-side closure check.

## Verified Workflow

### Quick Reference

```bash
# 1. Run installed exchange helpers by absolute path from a clean working directory.
ls *.py 2>/dev/null   # expect no helper copies in the working directory
python3 <installed-skill>/scripts/mk_issue_snapshot.py --repo <owner>/<repo> --number <issue> > snapshot.json
python3 <installed-skill>/scripts/issue_exchange.py inspect snapshot.json

# 2. Re-derive claims at the plan's recorded base, not at a moving default branch.
git merge-base --is-ancestor <cited-commit> <base> && echo ancestor
git show <base>:<path> | grep -c '^def <name>('

# 3. Recover the previous carrier revision from forge edit history and diff visible text.
#    Each node's diff is the body as of that edit; the list is newest first.
#    Recompute visible digests as sha256(pre-marker text with trailing whitespace trimmed).
python3 <installed-skill>/scripts/issue_exchange.py prepare-review request.json > prepared.json

# 4. Fresh snapshot, identical re-prepare, publish the exact body, readback, verify.
python3 <installed-skill>/scripts/mk_issue_snapshot.py --repo <owner>/<repo> --number <issue> > snapshot2.json
python3 <installed-skill>/scripts/issue_exchange.py prepare-review request2.json > prepared2.json
cmp prepared.json prepared2.json && echo IDENTICAL
python3 <installed-skill>/scripts/issue_exchange.py verify-publication verify.json
```

### Suggested Approach

1. **Bind identities from a fresh canonical snapshot.** Build the snapshot only with the installed producer. Confirm the current plan revision, its body digest, the requirements digest, the exchange identity, and the scope. Treat a later default-branch tip as relevance evidence, not as identity drift, when the plan binds an earlier recorded evidence base.
2. **Re-derive each closure from primary evidence at the recorded base.** For each answered required finding, take its closure condition and prove it yourself:
   - Map the requirement source to concrete entities. For example, map each listed test node ID to its unique definition name, count plain and parametrized expansions separately, and confirm the total.
   - Recompute the cited change arithmetic from the diff itself: count removed definitions, subtract the modified-and-retained definition that is removed and re-added, and compare the resulting set with the requirement-derived set (set equality, not count equality alone).
   - Check existence or absence of every named entity at the base (`git show <base>:<path>`), check the behavioral claim in the code or config at the base, and confirm cited commits are ancestors of the base.
   - Do not adopt the author's arithmetic, the author's evidence, or the earlier round's narrative. Re-run the check and record the command output that proves it.
3. **Prove the correction is scoped and accepted content is retained verbatim.** The live forge body holds only the current revision. Fetch the comment edit history and take the earlier edited body:
   - Edit-history nodes are newest first, and each node's `diff` is the body as of that edit (post-edit content). The oldest node is the earliest edited body; the creation body is not guaranteed to appear.
   - Extract each revision's visible content (the text before the carrier marker) and recompute its digest under the carrier convention: trim trailing whitespace from the visible region. Match both digests with the bound artifact digests.
   - Diff the two visible texts. Every changed line must sit at a finding location. Any section that an earlier round accepted or adjudicated must be byte-identical unless the finding names it.
   - Check that negative or exclusion statements in the text remain correct, and that retained verification steps were not dropped.
4. **Verify the helper diagnostic surface before you trust a rejection.** Run the installed helpers as scripts by absolute path from a working directory that contains no local Python copies of helper modules. A copied sibling module in the working directory can shadow an import and produce a false malformed-carrier diagnostic. Do not edit a carrier, snapshot, or envelope by hand to clear a suspicious diagnostic.
5. **Prepare one reviewer assessment.** Use the helper with complete coverage, one `resolve` response for each answered required finding in the ledger order, and no new findings when none remain. Keep the declared scope. Confirm the prepared operation updates the retained review comment and that the reducer computes the expected verdict, phase, and next action.
6. **Re-prepare on a fresh snapshot and publish only the prepared bytes.** Take a new snapshot, inspect it, and prepare the same event again. Require the same precondition and a byte-identical prepared operation. Publish exactly the prepared body through the forge. Take a fresh snapshot again and run publication verification. Report a favorable result only after the receipt verifies.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Adopt the author's count | Accepted the author's stated definition count and derivation in the review text | The narrative count was off by one because one modified definition was removed and re-added in the same diff | Derive the set from the requirement entities and net diff arithmetic; prove set equality |
| Measure at the current default branch | Checked claim membership and absence only on the moving default-branch tip | The plan binds an earlier base; a moving tip changes unrelated content and does not decide the claim's truth | Re-derive at the recorded base; use the current tip only for relevance, and do not treat its movement as drift |
| Diff against remembered or local prior text | Compared the new revision with an unsaved copy of the earlier plan text | The earlier carrier body was not retained locally after the author update | Recover the earlier body from forge edit history and match both visible digests to the bindings |
| Trust the newest edit node as the prior revision | Read the first edit-history node as the previous version | Each node is the post-edit body, so the newest node equals the current body | Read newest first; use the next older node as the prior revision, and the oldest node for the earliest version |
| Run a copied helper from the session directory | Invoked a local copy of an exchange helper beside other copied modules | A copied sibling module shadowed the helper import and produced a false malformed-carrier diagnostic | Run installed helpers by absolute path from a directory with no local Python helper copies |
| Skip the fresh re-prepare | Published from an earlier prepared result without a new snapshot and second prepare | The contract requires a fresh snapshot and identical prepared operation before the write | Re-snapshot, re-prepare, compare bytes, publish only the prepared body, then verify the readback |

## Results & Parameters

### Configuration

```yaml
round_review:
  evidence_base: recorded plan base commit
  closure_check: re-derive entities, net diff arithmetic, and base evidence
  correction_scope: diff recovered prior visible content with current visible content
  digest_convention: sha256 of pre-marker visible text with trailing whitespace trimmed
  helper_invocation: installed absolute path; working directory without local helper copies
  responses: one resolve per answered required finding in ledger order
  prepublication: fresh snapshot and byte-identical re-prepare
  postpublication: readback and publication verification
```

### Expected Output

- One reviewer assessment update for the retained review comment, with a `resolve` response for each finding proven closed and no new finding when the correction is scoped.
- The reducer computes the terminal verdict and the next action from the responses.
- The verified publication receipt carries the operation digest, the body digest, the comment identity, and the verified precondition.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An issue-plan review exchange | Independent round-2 re-verification of two author fix closures | [notes](./review-exchange-issue-plan-closure-reverification.notes.md) |

## References

- [Review exchange epoch token classification](review-exchange-epoch-token-classification.md)
- [Review exchange head refresh carrier repair](review-exchange-head-refresh-carrier-repair.md)
- [Review exchange assessment canonical response order](review-exchange-assessment-canonical-response-order.md)
- [Forge content revision recovery](tooling-forge-content-revision-recovery.md)
- [Review exchange plan-only requirements rebind](review-exchange-plan-only-requirements-rebind.md)
