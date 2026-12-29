---
name: review-inline-finding-marker-final-line
description: "Put the review-finding marker on the final top-level line of every inline review comment body before publication, and treat a published wrong-position marker as an unrecoverable delivery block. Use when: (1) you prepare inline finding comments for a pull-request review-exchange carrier and must position the finding marker, (2) a delivery helper rejects with 'The Athena review-finding marker is not final.', (3) an inline comment body parses as valid Markdown and contains the finding marker but not on its final line, (4) a publication readback confirmed that the marker exists but did not check its line position, or (5) you must decide how to recover after the wrong-position marker is already published."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - pr-review
  - review-exchange
  - inline-finding
  - marker-placement
  - delivery-blocked
  - immutable-records
  - publication-anchor
---

# Review Inline Finding Marker Final Line

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Keep every published inline review finding comment deliverable by putting the finding marker on the final top-level line before publication. |
| **Outcome** | Operational. A round-1 carrier published inline finding comments whose marker was the first line of each body. The bodies parsed as valid Markdown and carrier extraction passed. The label-delivery helper then rejected the published batch with `The Athena review-finding marker is not final.` Because submitted review comments are immutable, the exchange could not be repaired and the label-delivery lane stayed blocked. Later rounds without new inline findings published and read back cleanly. |

## When to Use

- You prepare inline finding comment bodies for a pull-request review-exchange state carrier.
- A delivery helper rejects a published or prepared inline batch with `The Athena review-finding marker is not final.`
- A comment body is valid Markdown and carries the finding marker, but the marker is not on its final line, for example because it was written first as a heading line.
- A publication readback checked that the marker exists but did not check its placement.
- You must decide whether to edit, delete, or repost a published comment to correct marker placement.

## Verified Workflow

### Quick Reference

```text
inline comment body layout:
  <finding text: severity, location, impact, evidence, closure condition>
  <!-- HomericIntelligence:review-finding:v1 exchange=<exchange-id> id=F-NNN -->

marker rule:
  one marker; own top-level line; FINAL line of the body; no text after it
```

The marker must be the last line of the inline comment body. A marker on the first line, or before later paragraphs, is a delivery-blocking defect even when the body parses.

### Suggested Approach

1. **Put the marker last.** Compose each inline finding body with the finding prose first and the marker as its own final top-level line. Do not put the marker first as a heading or identifier line.
2. **Validate placement with delivery-side semantics before publication.** The carrier extractor and the Markdown parser do not check marker order. For each inline body, confirm that the final non-empty line is the finding marker and that no text follows it. Treat "carrier extracted" and "body parses" as insufficient evidence for the inline batch.
3. **Read back placement, not only presence.** After publication, fetch each created inline comment and compare its body bytes to the prepared body. A readback that confirms the marker text exists, but not that it is the final line, does not prove deliverability.
4. **Treat the published wrong-position marker as immutable.** Do not try to repair it in place. Deleting a submitted review is rejected; deleting or editing its inline comments breaks the anchor batch that the delivery helper verifies against the published review; an edited comment or review fails the immutability checks of every later delivery attempt. Re-posting at the same head creates a duplicate or a conflicting carrier.
5. **Stop the delivery lane and report it.** When the wrong-position marker is already published, stop label delivery for that exchange, record the exact rejection text, and route the label and thread ledger to a human with label permission. Do not write labels from a helper that cannot verify the exchange.
6. **Continue the content lane.** Later reviewer rounds can still publish and read back at the current head. If a later round introduces no new anchorable findings, its inline batch is empty and carries no marker-placement risk.
7. **When the helper is unavailable,** apply the same invariant by inspection: the marker is the final top-level line of each inline comment body, and the body contains no other marker.

### Diagnostics

| Rejection text | Cause | Recovery |
| ---------------- | ------- | -------- |
| `The Athena review-finding marker is not final.` | An inline comment body carries the finding marker before its final line, often on the first line. | Before publication: move the marker to the end of the body and rebuild only the comment entry. After publication: stop delivery and escalate; the batch is immutable. |
| `The Athena review-finding marker is inside an open Markdown block.` | An unclosed Markdown block, for example a bare angle-bracket placeholder, leaves the marker not on a top-level line. | Close the block so the marker returns to its own final top-level line. See [review-inline-comment-body-markdown-parity.md](review-inline-comment-body-markdown-parity.md). |

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Marker on the first body line | Composed inline finding bodies with the finding marker on the first line, followed by the finding prose | The Markdown parser and the carrier extractor accepted the bodies, but the delivery helper rejected the published batch: the marker must be the final line | Placement is a separate rule from Markdown validity; the marker text and the marker position have different validators |
| Recovery by editing or deleting the published comment | Tried to delete the review, delete the inline comments, edit the bodies, dismiss the review, or post a corrected review | Deleting a submitted review is rejected; the anchor batch equality fails without the original comments; edited records fail immutability checks; a second review creates duplicate or conflicting carriers | A published wrong-position marker has no in-protocol repair; prevent it before publication |
| Readback that checked the marker text only | Verified that the published comment body contained the marker and had the expected digest, then assumed delivery would pass | The readback checked presence, not order, so the defect survived publication and surfaced only at the label delivery step | Read back the delivery-side properties that the helper enforces, not only the relationships that are easy to compare |

## Results & Parameters

### Configuration

```yaml
inline_finding_body:
  prose: "severity, location, impact, evidence, closure condition"
  final_line: "<!-- HomericIntelligence:review-finding:v1 exchange=<exchange-id> id=F-NNN -->"
  marker_count: 1
  trailing_text: none
prepublication_check:
  - last non-empty line is the marker
  - no other marker in the body
  - body still parses with the strict Markdown parser
```

### Expected Output

- Each inline comment body ends with its single finding marker as the final top-level line.
- The delivery helper accepts the published anchor batch and continues to the label step.
- On a discovered violation after publication, the report names the exchange, the published review identity, the exact rejection text, and the human owner of the label lane.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A private repository pull-request review drive | Two-round review-exchange drive; round-1 inline comments published with a leading marker, a later round published with an empty inline batch | Generalized identifiers; details in [notes](review-inline-finding-marker-final-line.notes.md) |

## References

- [Validate carrier-bound Markdown bodies with the carrier parser](review-inline-comment-body-markdown-parity.md)
- [Review exchange visible content excludes marker](review-exchange-visible-content-excludes-marker.md)
- [Review exchange terminal carrier sole publisher](review-exchange-terminal-carrier-sole-publisher.md)
