---
name: pr-review-anchor-inline-eligibility
description: "Classify a new source finding as inline-anchorable or summary-only when you build a review carrier publication anchor manifest. Use when: (1) you prepare a publication anchor manifest or its annex for a reviewer round or terminal delivery, (2) you must split new findings between the inline comment batch and the summary finding list, (3) a finding location is on an unchanged line near a changed line, (4) you consider deriving hunk membership from zero-context diff ranges, or (5) a regenerated anchor manifest or a partition check rejects the proposed inline and summary split."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - pr-review
  - review-exchange
  - anchor-manifest
  - anchor-annex
  - inline-comment
  - summary-finding
  - unified-diff
  - hunk-context
  - publication-anchor
---

# PR Review Anchor Inline Eligibility

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Decide whether a new finding location is inline-anchorable or summary-only before a review carrier publishes its anchor manifest. |
| **Outcome** | Operational. One terminal GO delivery in a round-1 review had a finding on an unchanged line. Zero-context diff arithmetic classified the location as summary-only, while the anchor-proof helper classified it inline. Delivery regenerated the manifest, accepted the helper's partition, and resolved both inline threads. |

## When to Use

Use this skill when these conditions apply:

- You prepare a publication anchor manifest, or its annex, for a new reviewer carrier.
- You must partition the new findings of a round into the inline comment batch and the summary finding list.
- A finding location is on an unchanged line that is near a changed line, and you must decide if it can anchor inline.
- You consider deriving hunk membership from zero-context diff ranges with `git diff -U0`, or from added-line ranges.
- A regenerated anchor manifest or a comment-partition check rejects the proposed inline and summary split.

## Verified Workflow

### Quick Reference

```bash
# Decide eligibility with the anchor-proof helper, not by hand.
python3 <pr-review-scripts>/anchor_proofs.py \
  --source <immutable-source-checkout> \
  --base-oid <reviewed-base-oid> \
  --head-oid <reviewed-head-oid> \
  --findings <ordinary-findings.json> > anchor-manifest.json

# findings.json is one list of objects:
#   {"id": "F-001", "location": "<path>:<line>", "side": "RIGHT"|"LEFT"}
# Read each emitted entry "publication" field:
#   "inline"  -> inline comment batch, with the same path, side, and line
#   "summary" -> visible summary text, or terminal summary_finding_ids list
```

### Suggested Approach

1. Bind the immutable source first. The helper reads Git objects only and requires the base and head commits and one merge base. Use the base commit that the review record bound as the base OID.
2. Classify with the helper over the default-context unified diff. The helper emits one entry per finding: `inline` with path, side, and line, or `summary` with a reason (`outside_bound_hunks` or `non_source_location`). Treat the emitted `publication` field as the authority.
3. Define the eligibility predicate from the default-context hunk sets. A RIGHT-side line is inline-eligible when it falls inside a hunk of the immutable diff range: a changed line, or one of the context lines that the unified diff shows around that change. A summary-only location lies outside both hunk sets (`outside_bound_hunks`) or has no source coordinate (`non_source_location`).
4. Keep the coordinate exact. Use `<relative-path>:<positive-line>` for the state location and the same path, side, and line for the inline comment entry. Do not use ranges or prose in a finding location that must anchor inline.
5. Partition the exact set. Put each inline entry in the inline comment batch. Put each summary entry in the visible summary, or in the `summary_finding_ids` list of a terminal closure manifest. The two sets must not overlap, and their union must equal the new findings of the round. A delivery helper regenerates the manifest from immutable source and rejects a wrong split before any forge write.
6. Keep the annex bytes exact. Paste the canonical one-line manifest that the helper emitted into the anchor annex, and do not edit it. Regeneration on delivery compares the parsed manifest with the source-derived manifest.
7. Treat the LEFT side conservatively. A LEFT location uses the merge-base file line, and the helper rejects the finding when the file content at the current base differs from the merge-base content or when a file is unavailable. Do not map line numbers between different base files to make the finding inline.
8. When the helper is unavailable, apply the same predicate from the unified diff. Read the default-context hunk headers, not zero-context ones, and test if the line falls inside a hunk range. Report the fallback and name the missing helper.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Derive hunk membership from zero-context diff ranges | Read the `git diff -U0` hunk headers to decide if a location fell inside a hunk | Zero-context hunks list only changed lines. A finding three lines above the first changed line was outside the zero-context ranges but inside the default-context hunk as leading context. The helper classified it inline while the manual result was summary-only | Use the anchor-proof helper classification. Zero-context ranges omit the context lines that make a location inline-eligible |
| Treat an unchanged line as summary-only | Assumed that a location on an unchanged line cannot anchor inline because the line was not added or removed | A line inside a hunk as context is part of the hunk range and is inline-eligible on the RIGHT side | Test hunk membership with default context, not changed-line status |

## Results & Parameters

### Configuration

```text
input      : one list of new ordinary findings: id, location (<path>:<line>), side (RIGHT default, LEFT)
command    : anchor_proofs.py --source <checkout> --base-oid <record-base-oid> --head-oid <head-oid> --findings <findings.json>
output     : anchor manifest v1: base_oid, head_oid, merge_base_oid, diff_policy,
             hunks_sha256 (author_intent, current_target), findings[]
entry      : {"id", "line", "path", "side", "publication": "inline"|"summary", ["reason"]}
inline     : line inside a default-context hunk of the immutable diff range (changed or context line)
summary    : "outside_bound_hunks" (line exists, outside both hunk sets) or "non_source_location" (no source coordinate)
partition  : inline -> inline comment batch; summary -> visible summary or terminal summary_finding_ids
annex      : paste the canonical manifest JSON exactly; delivery regenerates and compares it
```

### Expected Output

- Each entry carries `publication=inline` or `publication=summary`.
- The inline comment batch and the summary list are disjoint and complete over the new findings.
- A delivery that regenerates the manifest from immutable source accepts the partition and the annex bytes.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal repository review flow | Terminal GO delivery for a round-1 review with two new nonblocking findings. One finding sat on an unchanged line in the leading context of a default-context hunk, three lines above the first changed line. The helper classified it inline. The regenerated-manifest check and the comment-partition check accepted the split, and delivery resolved both inline threads | [notes](pr-review-anchor-inline-eligibility.notes.md) |

## References

- [review-exchange-terminal-manifest-construction](review-exchange-terminal-manifest-construction.md) — terminal closure manifest construction, anchor annex placement, and partition fields.
- [review-exchange-terminal-carrier-sole-publisher](review-exchange-terminal-carrier-sole-publisher.md) — publisher routing and terminal delivery recovery.
- [pr-review-carrier-prepublication-enumeration](pr-review-carrier-prepublication-enumeration.md) — enumerate existing carrier records before publication.
