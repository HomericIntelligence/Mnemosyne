---
name: documentation-sole-absorber-removal-gating
description: "Plan and gate the removal of absorbed documentation sources in a multi-issue consolidation: build the section-to-absorber map from live issue bodies, wait for the absorber pages to merge, verify a complete line-level map before deletion, and repair inbound references in the removal change. Use when a facet issue is the sole absorber that deletes shared source files after sibling issues absorb their sections."
category: documentation
date: 2026-12-29
version: "1.1.0"
user-invocable: false
tags:
  - documentation
  - consolidation
  - absorption
  - sole-absorber
  - removal-gating
  - content-migration
  - inbound-reference-repair
  - line-map
  - multi-issue
  - merge-order
---

# Sole-Absorber Removal Gating for Absorbed Documentation Sources

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Delete shared documentation source files only after sibling issues absorb their sections and a line-level map shows that no content is lost. |
| **Outcome** | Planning rule set from one approved plan epoch and its review. The removal was not executed; treat the workflow as unverified until a removal pull request completes. |

In a multi-issue documentation consolidation, several sibling issues absorb different
sections of shared source files. One facet issue is the sole absorber: it deletes the
source files after the siblings close. The deletion is a content migration, not a
cleanup. It has three gates: a correct ownership map, merged absorber pages, and proved
line coverage with repaired references.

## When to Use

- An issue is named the sole absorber that deletes shared documentation files whose sections sibling issues absorb.
- Sibling issue bodies and plans divide one source file by section or line range.
- A tracker blocks the deleting issue on absorber issues that are not merged yet.
- You plan or review the deletion pull request for such an issue.
- A sibling plan's ownership summary disagrees with a sibling issue body.

## Verified Workflow

### Quick Reference

```text
source lines -> one owner per range (read from the live issue bodies)
               |- sibling page: wait for its merge
               `- owning index page: this issue owns the residue
deletion gate = all absorbers merged
             + page merged and in the navigation
             + every source line mapped once (or a recorded drop with a reason)
             + every inbound reference repaired
             + strict documentation build passes
```

```bash
# derive the map from live bodies and the merged tree, not from one plan summary
gh issue view <sibling> --repo <owner>/<repo> --json body

# find inbound references before deletion: basenames catch links, nav, and tables
git ls-files '*.md' | xargs grep -n '<removed-basename>' || true
```

### Suggested Approach

1. **Build the ownership map from each claimant's own issue body.** Read every sibling
   issue body and every published sibling plan. A sibling plan summary can group ranges
   under issues that do not claim them: in the source case, one plan listed two sections
   under a group of issues, while another sibling's issue body explicitly claimed both
   sections. Record each source range with the issue that claims it in its own body.
   Record ranges that no sibling claims as residue of the sole-absorber index page. Bind
   the map to the planning base and give line ranges.
2. **Keep the deletion in the sole absorber only.** Sibling issues copy their content
   into their pages and leave the shared sources intact. Every intermediate merge then
   keeps links and the build valid.
3. **Gate page creation and removal on the absorber merges.** The owning index page links
   the sub-pages, so it can open only after the sub-pages exist. Prefer two pull requests
   under the sole-absorber issue: one adds the page, one removes the sources. Verify the
   merged tree; do not trust plan status.
4. **Require a complete, disjoint line map before deletion.** Rebuild the map against the
   source files of the merge-day tree. Enumerate the source headings and confirm that each
   claimed range starts at a heading and the ranges cover the file through its final line.
   Classify an uncovered line by content: a gap that holds only blank separator lines
   between two ranges is not an orphan. Every content line maps to exactly one absorbing
   page and heading, or is a recorded intentional drop with a reason. Put the map and a
   per-range comparison (method and result) in the removal pull request description. Use
   a structural line map, not a prose-wording test.
5. **Repair every inbound reference in the removal change.** Search each removed file's
   basename across the site, the navigation file, and data inventories or checkers.
   Classify each hit before you edit: it is a repair target only when it resolves to the
   removed path. Exclude the removed files' own cross-links and references to a surviving
   file whose name contains the removed basename (for example a decision record named
   after the removed page, its index row, and its navigation entry). Repoint or drop each
   real hit. A strict documentation build fails on a dangling link, and an inventory
   checker fails on a row that names a removed file. The pre-deletion audit in
   [mkdocs-markdown-doc-site-build-and-pr-workflow](mkdocs-markdown-doc-site-build-and-pr-workflow.md)
   covers the reference sweep.
6. **Treat a link target in a record as reference maintenance.** Check the record status.
   A draft record changes through the reviewed pull request. For an accepted record,
   change only the link target and leave the decision content, wording, and status
   untouched. Do not write a superseding record to repair a link; the superseding path
   changes a decision, not a reference. Cite the repository policy that sanctions
   reference repair of removed files. If review rules that the edit needs approval, record
   the approval fallback for that line and continue the remaining work.
7. **Account for module-level rewrites.** Absorbed ranges can hold commands and
   procedures that architecture prose forbids. Record each rewritten or dropped line with
   a reason in the map instead of hiding the gap.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Copy a sibling plan's ownership summary as the map | Reused one sibling plan's sentence that grouped several sections under a set of issues | The live issue body of another sibling claimed two of those sections, so the map contained a gap and a wrong owner | Derive each range's owner from that owner's own issue body; keep unclaimed ranges as index residue |
| Reuse a sibling plan's code-anchor line windows without re-derivation | Cited a sibling plan's line ranges for the lifecycle states | The sibling review found the windows slipped by a few lines around the method definitions | Re-derive the anchors or use the review-corrected windows before citing them in another plan |
| Name reference-repair files only in the plan prose | The plan body listed every repaired file, but the canonical scope set named only the primary targets | Review recorded a scope-fidelity gap because review coverage comes from the declared scope set | Declare every modified path in the canonical scope set, including reference repairs |

## Results & Parameters

### Removal gate checklist

```yaml
removal_gate:
  absorbers_merged: true       # verified in the merged tree, not in plans
  index_page_merged: true
  line_map: complete           # every source line has one owner or a recorded drop
  inbound_references: repaired # site pages, nav, inventory rows
  strict_build: zero_warnings
  inventory_checker: exit_zero
```

### Expected Output

- One line-map table in the removal pull request description with a per-range result.
- Strict documentation build passes with zero warnings after the removal.
- The inventory checker exits 0 against the updated rows.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Private documentation consolidation (generalized) | Approved plan epoch and review for a sole-absorber component documentation issue | Planning only; no removal was executed. The review returned GO with nonblocking findings on ownership mapping, reference repair policy, and coverage accounting. |

## References

- [mkdocs-markdown-doc-site-build-and-pr-workflow](mkdocs-markdown-doc-site-build-and-pr-workflow.md)
- [stale-documentation-audit-and-broken-reference-repair](stale-documentation-audit-and-broken-reference-repair.md)
- [architecture-cross-repo-migration-verify-issue-inventory](architecture-cross-repo-migration-verify-issue-inventory.md)
- [planning-epic-verify-live-child-state](planning-epic-verify-live-child-state.md)
