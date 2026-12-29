---
name: planning-absorb-deleted-source-disposition
description: "Absorb the disposition of a named source document that an unrelated cleanup removed before the owning issue ran. Use when an absorption deliverable names a file that is already absent at the implementation base, when an early cleanup pull request deleted legacy per-issue plans ahead of the wave issue that owns them, or when a reviewer must decide whether history-recovered absorption is legitimate."
category: documentation
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - absorption
  - deleted-source
  - git-history
  - cleanup-vs-supersession
  - ownership-sweep
  - documentation-migration
  - disposition-inventory
  - no-op-deliverable
  - plan-recovery
  - reviewer-adjudication
---

# Absorb the Disposition of a Deleted Source Document

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Decide whether a named source document that an earlier cleanup removed is still owed to the absorbing issue, and satisfy the absorption from Git history without restoring the file. |
| **Outcome** | Operational. An independent plan review verified the cleanup classification, the unique absorber, the history-recovered disposition inventory, and the continued-absence check; verdict GO. |

A migration wave can give each legacy record to one owning issue: absorb the content of a source
path and remove that path as the issue's own deliverable. The source file can disappear first when
an unrelated cleanup pull request deletes legacy records ahead of the wave. The file is then absent
at the base, and a naive plan restores it, treats the premise as void, or absorbs the whole old file
without proof of ownership. Classify the removal, recover the content from the removal parent, and
convert the removal deliverable into a continued-absence check.

## When to Use

- An issue requires absorbing the content or disposition of a named source file, and that file does
  not exist at the implementation base.
- An issue lists the source file as a removal deliverable, and the tree already does not track it.
- A cleanup pull request (legacy-record removal, architecture rewrite) removed per-issue plans or
  decision records before the owning wave issue ran.
- You review a plan that proposes to absorb content from a file recovered from Git history; you must
  judge whether that absorption is legitimate for the current state.

## Verified Workflow

### Quick Reference

```bash
# Prove absence at base and find the removal.
git cat-file -e "$BASE:$source_path" 2>/dev/null || echo "absent at base"
git log --follow --oneline -- "$source_path"
git show "$removal_sha" --stat -- "$source_path"

# Confirm the removal is in the base history and recover the exact content.
git merge-base --is-ancestor "$removal_sha" "$BASE" && echo "removal ancestor of base"
git show "$removal_sha^:$source_path" | wc -l

# Classify the removal: cleanup or supersession/transfer.
gh pr view "$removal_pr" --json title,body --jq '.title, .body'

# Prove absorption ownership is unique among siblings and the closeout issue.
for n in <sibling-issues> <closeout-issue>; do
  printf '#%s: ' "$n"
  gh issue view "$n" --json body --jq .body | grep -ci "<source-basename>"
done
```

### Suggested Approach

1. **Establish the current state at the base.**
   - Show that the named source path is absent (`git cat-file -e` or `git ls-files`).
   - Find the removal commit (`git log --follow --oneline -- <path>`) and the merge pull request
     that owns it.
   - Confirm the removal commit is an ancestor of the base commit (`git merge-base --is-ancestor`).
   - Record the base commit, the removal commit, and the removed line count
     (`git show <sha> --stat -- <path>`).

2. **Classify the removal: cleanup or supersession.**
   - Read the removal pull request body. A legacy-removal or cleanup section ("stale per-issue plan
     records", "legacy records") removes the file as an archive cleanup. It does not transfer the
     content.
   - A supersession, relocation, or content-preservation statement names where the content went.
     Follow that owner. The absorption obligation then belongs to the new owner or is already
     discharged; do not absorb twice.
   - When the cleanup pull request lists preserved subsections from a deleted record, check whether
     the source content is in that list.
   - A cleanup removal without content transfer leaves the disposition owed to the named absorbing
     issue.

3. **Prove the absorbing ownership is unique.**
   - Treat the issue's "sole absorber" sentence as a hypothesis.
   - Sweep the sibling issue bodies, the closeout issue body, and any sibling plans for the source
     path or its title.
   - Record the sweep result: the checked issue count and any matching absorption claims. When
     another live issue claims the same absorption, do not absorb in both. Record the conflict and
     select one owner or withhold.
   - When the sweep finds no competing claim, record that absorption ownership is unique.

4. **Recover the content from the removal parent. Do not restore the file.**
   - Read the exact pre-removal bytes with `git show <removal-sha>^:<path>`.
   - Partition the recovered content into a disposition inventory:
     - **Current disposition**: the rule or decision that the new owner page must record.
     - **Merged predecessor stages**: history only. Record the inheritance; do not restate retired
       stage machinery.
     - **Foreign-owned content**: parts that another live issue owns. Name that issue and exclude
       the part from this issue (scope fidelity).
     - **Historical verification prose**: per-slice review and validation status. Route it to the
       validation-policy surface, not the new architecture page.
   - State that no content is lost because Git history retains the source at the removal parent.

5. **Convert the removal deliverable into a continued-absence check.**
   - When the issue lists the removal of the source path as a deliverable and the file is already
     absent at the base, that deliverable is satisfied on the tree.
   - The plan's change set contains no deletion. It contains a check that the file stays absent at
     implementation time: restore nothing; delete nothing.
   - Do not restore the source to absorb it. Do not add a deletion step for a file that does not
     exist at the base.

6. **Reviewer adjudication.**
   - Accept history-recovered absorption only when all four checks pass:
     1. the removal pull request reason is cleanup, not supersession or transfer;
     2. the ownership sweep shows no competing absorber;
     3. the disposition inventory maps item for item to the recovered content; and
     4. the plan neither restores the source nor invents a deletion.
   - Reject the absorption when the content was already transferred to an owner (re-anchor there),
     when another live issue owns the absorption, or when the inventory drops or invents items.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Attempt 1 | Treated the absent source path as a void premise and stopped or closed the issue. | A cleanup pull request had removed the file as legacy records; the content was not transferred. The issue still owed the disposition, so stopping would drop the requirement. | Classify the removal as cleanup or supersession before you declare the premise void. |
| Attempt 2 | Planned to restore the deleted file to absorb it, or planned a delete step for the removal deliverable. | The tree already satisfied the removal deliverable. Restoring re-creates a file that the cleanup retired; a delete step names a file that does not exist at the base. | Recover content from `<removal>^`, restore nothing, and convert the removal deliverable into a continued-absence check. |
| Attempt 3 | Absorbed the whole recovered file, including merged-stage content and another issue's slice. | Merged stages are history, and the other slice belongs to a live owning issue. Absorbing them duplicates scope and conflicts with that owner. | Partition the recovered content into current, merged-predecessor, foreign-owned, and historical dispositions, and exclude foreign-owned parts. |
| Attempt 4 | Accepted a plan's "sole absorber" sentence and its history-based absorption without independent checks. | The sentence is the author's claim. Only the removal pull request body and the sibling sweep show that the removal was cleanup and that no other issue owns the absorption. | Read the removal pull request body and run the ownership sweep. Both negative checks are part of acceptance. |

## Results & Parameters

- `base_commit`: the implementation base that must show the source absent.
- `removal_commit` and `removal_pr`: the merged change that deleted the source;
  `removal_is_ancestor`: true when the removal commit is an ancestor of the base.
- `removed_lines`: exact line count from `git show <sha> --stat -- <path>`, with the recovery byte
  identity.
- `removal_reason`: `cleanup` or `supersession_or_transfer`; a cleanup reason keeps the absorption
  obligation live.
- `ownership_sweep`: issue numbers checked (siblings and closeout) and matching absorption claims;
  `unique` or `conflict`.
- `disposition_inventory`: one entry per recovered item, classed `current`, `merged_predecessor`,
  `foreign_owned` (with the owning issue), or `historical_validation_prose`.
- `removal_deliverable`: `already_satisfied_at_base`, with a continued-absence verification
  instruction (restore nothing, delete nothing).
- `no_content_lost`: cite the removal commit and path; Git history retains the bytes.

### Expected Output

- An evidence-backed removal classification with the removal pull request body excerpt.
- An ownership sweep result covering every sibling issue and the closeout issue.
- A disposition inventory that maps item for item to the recovered file content.
- A plan change set that creates or edits only the owning page and its navigation, with no
  restoration and no deletion.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Generalized | Independent plan review of a documentation composition page in a multi-issue migration wave | A legacy per-issue plan file was named for absorption and removal. An unrelated cleanup pull request had deleted it before the wave ran. The removal pull request body recorded a legacy-records cleanup with no content transfer. The sibling and closeout sweep found no competing absorber. Recovery from the removal parent mapped item for item onto a four-part disposition inventory, and the removal deliverable became a continued-absence check. Review verdict: GO with one non-blocking citation-range finding. |

## References

- [Planning: Verify Premises Before Acting](planning-verify-issue-premise-before-implementing.md) —
  the temporal check for absent premise paths (`git log --full-history`, `git show <removal>^:<path>`).
- [Planning a Sub-Issue That Absorbs an Existing Module Into an Unmerged Stage](planning-absorb-existing-module-into-unmerged-stage.md) —
  the sibling absorption case where the source exists and the destination is unmerged.
