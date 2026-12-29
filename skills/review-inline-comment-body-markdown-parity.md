---
name: review-inline-comment-body-markdown-parity
description: "Validate carrier-bound Markdown bodies with the same strict parser that the delivery helper applies, before publication or preparation. Use when: (1) you prepare inline finding comments for a review carrier and the carrier itself already parses, (2) you prepared visible content for an issue-plan comment through the issue-exchange preparation helper, (3) a publish, delivery, or preparation attempt rejects a body as an open HTML block, an open code fence, or ambiguous HTML and code-delimiter precedence, (4) comment or plan bodies contain path, identifier, or date placeholders written with angle brackets, such as a user-home segment or a date template, (5) a rejection names a body-level guard without a line number and you must locate the defect, or (6) you need a bounded pre-publication check that costs no forge write."
category: ci-cd
date: 2026-11-02
version: "1.1.0"
user-invocable: false
verification: verified-local
tags: [pull-request, code-review, markdown, validation, fail-closed, inline-comments, issue-plan, visible-content, html-code-precedence, placeholder, prefix-bisection]
---

# Validate Carrier-Bound Markdown Bodies with the Carrier Parser

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-02 |
| **Objective** | Catch an unpublishable Markdown body before any forge write, by applying the helper's own strict Markdown parser to each body that the carrier validates: inline review comments and issue-plan visible content. |
| **Outcome** | Operational. A carrier body parsed clean and its extraction succeeded, yet the delivery helper rejected the batch at pre-publication validation because two comment bodies contained bare angle-bracket placeholders. Wrapping each placeholder in inline code spans cleared the rejection with no change to the finding identities, the state envelope, or the visible content. The write attempt failed closed with zero forge mutation. A later issue-plan preparation rejected its visible content with a second guard message for the same defect; prefix bisection located the line, and the same code-span repair prepared cleanly. |

## When to Use

- You prepared inline finding comments for a pull request review carrier.
- You prepared visible content for an issue-plan comment through the issue-exchange preparation helper.
- The carrier or visible content parses, and you are tempted to conclude the whole batch is valid.
- A helper rejects a body with an open HTML block, open code fence, or ambiguous HTML and code-delimiter precedence error.
- A rejection names a body-level guard and gives no line number.
- Comment or plan bodies quote path, identifier, or date placeholders that use angle brackets.
- You want a bounded pre-publication check that makes no forge write.

## Verified Workflow

### Quick Reference

Parse each comment body with the same parser the helper uses, before publication:

```bash
python3 - <<'PY'
import json, sys
sys.path.insert(0, "<review-exchange-skill>/scripts")
import review_exchange

for comment in json.load(open("<inline-comments>.json")):
    try:
        review_exchange.top_level_markdown_lines(comment["body"], require_closed=True)
        print("OK  ", comment["path"], comment["line"])
    except review_exchange.ProtocolError as error:
        print("FAIL", comment["path"], comment["line"], "->", error)
PY
```

An inline comment body, or an issue-plan visible content body, is valid only when this
call succeeds on the complete body. A carrier extraction that succeeds proves the
carrier and the visible content, not the separate comment bodies.

Run the same call on the visible `content` string of a `prepare-plan` or `prepare-review`
request before you submit the request:

```bash
python3 - <<'PY'
import json, sys
sys.path.insert(0, "<review-exchange-skill>/scripts")
import review_exchange

request = json.load(open("<prepare-request>.json"))
try:
    review_exchange.top_level_markdown_lines(request["content"], require_closed=True)
    print("OK  visible content")
except review_exchange.ProtocolError as error:
    print("FAIL visible content ->", error)
PY
```

The issue-exchange prepare commands validate this field through the carrier renderer
before they return an operation.

### Suggested Approach

1. **Identify the parsers.** A review carrier, its visible content, each inline
   comment body, and each issue-plan visible content body are validated by separate
   call sites. A green check on one says nothing about the others. Treat "the
   carrier extracted" as evidence about the carrier only.
2. **Parse every body with the helper's own function.** Do not write a regex that
   approximates the rule. Call the same strict Markdown validator the helper calls,
   with its closed-block requirement enabled. This keeps the check honest when the
   parser changes.
3. **Find the real cause, not the symptom.** These rejections share one cause: a
   bare angle-bracket placeholder is read as an unfinished inline HTML tag. An
   unclosed code fence is the other body-formatting defect. Both are formatting
   defects, not content defects.
4. **Locate the line by prefix bisection when the message names no line.** Validate
   increasing line prefixes of the body with the same parser or the same preparation
   command. The first rejecting prefix ends at the defect line. Keep the repair on
   the body, not on the prefix test.
5. **Expect the message to change between the full body and a prefix.** The same bare
   placeholder gives an open HTML block rejection when no code delimiter follows it,
   and an ambiguous HTML and code-delimiter precedence rejection when a code span
   appears later in the body. A changed message across the full body and a truncated
   prefix is one defect, not two.
6. **Repair with the smallest edit that changes no identity.** Wrap each placeholder
   in inline code spans. Keep the finding text, the finding identifier, the location,
   the visible content, and the state envelope unchanged. A body fix must not force a
   new reduce pass or a new visible-content digest. This rule applies when a carrier
   or a prepared operation exists. For draft visible content that a prepare step
   rejected, no carrier or digest binds the content yet: change only the placeholder
   in the `content` argument and run the prepare step again. The prepare command exits
   1 and returns no operation, so the snapshot and the precondition do not change
   between the rejected attempt and the repaired one.
7. **Re-parse after the edit.** Confirm every body passes before the next publication
   or preparation attempt.
8. **Classify the rejection correctly.** A pre-publication or pre-preparation input
   rejection is safe: fix the input and resubmit. The issue-exchange prepare command
   exits 1 with the diagnostic and returns no operation. Confirm the forge shows no
   partial mutation. Do not treat it as a carrier-history structural rejection.
9. **When the helper is unavailable,** still apply the invariant: no carrier-bound
   Markdown body may contain a bare angle-bracket placeholder or an unclosed code
   fence. Wrap placeholders in code spans. State the check as a manual review step.

### Diagnostics

| Rejection text | Cause | Repair |
| ---------------- | ------- | -------- |
| `The Markdown body contains an open HTML block.` | A bare `<placeholder>` is read as an unclosed inline HTML tag. This is the message when no code delimiter follows the placeholder in the body. | Wrap the placeholder in inline code spans. |
| `The Markdown body contains an open code fence.` | An odd number of fence openers, or an opener without its closer. | Close every fence. |
| `The Markdown body has ambiguous HTML and code-delimiter precedence.` | A bare `<placeholder>` appears before a code delimiter later in the body, on the same line or a later line, so the parser sees unfinished HTML next to code spans. Same root cause as the open-block message. | Wrap the placeholder in inline code spans. |
| Marker is not a top-level line or is in an open block | A finding marker sits inside an unclosed block. | Close the block so the marker is the final top-level line. |
| A body-level rejection names no line | The guard reports the body, not the line that opened the block or the unfinished tag. | Bisect line prefixes with the same parser; inspect the end of the first rejecting prefix. |

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ------------ |
| Validate the carrier only | Confirmed that carrier extraction and visible-content parsing both succeeded, then handed the batch to the delivery helper | Extraction and visible parsing use different validators than the inline comment bodies; the helper rejected the batch at pre-publication validation | A passing carrier check is not evidence about the comment bodies. Parse each body with the helper's own validator. |
| Repair by rewriting the finding prose | Considered shortening the sentences that held the placeholders | Changes finding text and risks changing identities for a formatting defect | Repair the formatting only. Wrap the placeholder in a code span and keep the text and identifiers unchanged. |
| Locate the line by scanning the source with line-level checks only | Checked balanced backtick counts per line and HTML-before-backtick ordering by static inspection | The defect crosses lines: an unfinished tag on one line conflicts with a code span on a later line, so no single-line scan finds it | Use the parser on line prefixes to locate the line. Do not reimplement the guard. |

## Results & Parameters

### Configuration

Bare placeholders that a strict Markdown validator rejects, and their accepted forms:

| Form | Result |
| ------ | ------ |
| `/home/<user>` | Rejected: open HTML block |
| `` `/home/<user>` `` | Accepted |
| `<session>.jsonl.tmp` | Rejected: open HTML block |
| `` `<session>.jsonl.tmp` `` | Accepted |
| `Recorded on <YYYY-MM-DD>.` with no code delimiter later in the body | Rejected: open HTML block |
| `Recorded on <YYYY-MM-DD>.` with a code span later in the body | Rejected: ambiguous HTML and code-delimiter precedence |
| ``Recorded on `YYYY-MM-DD`.`` | Accepted |
| Unclosed triple-backtick fence | Rejected: open code fence |
| Closed fence | Accepted |

### Expected Output

- One line per body, marked OK or FAIL with its path and location.
- Zero FAIL lines before you hand the batch to the publisher or the preparation helper.
- For a body-level rejection without a line number, the first rejecting prefix ends at the defect line.

## Verified On

| Project | Context | Details |
| -------- | --------- | -------- |
| Internal review tooling | Terminal pull-request review delivery | A pre-publication rejection with no forge mutation, a code-span repair, and a successful retry. See [notes](review-inline-comment-body-markdown-parity.notes.md). |
| Internal review tooling | Issue-plan visible content preparation | A bare date placeholder rejected preparation before any forge write with the precedence guard; prefix bisection located the line, and the code-span repair prepared cleanly. See [notes](review-inline-comment-body-markdown-parity.notes.md). |

## References

- [Review exchange terminal manifest construction](review-exchange-terminal-manifest-construction.md)
- [Review exchange terminal carrier sole publisher](review-exchange-terminal-carrier-sole-publisher.md)
