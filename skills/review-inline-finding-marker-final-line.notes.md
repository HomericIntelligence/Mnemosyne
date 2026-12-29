# Review inline finding marker final line - supporting evidence

## Source context

A pull-request review-exchange drive published round-1 state carriers and reviewer
rounds through a COMMENT review. The round-1 reviewer batch contained two inline
finding comments, each built with its finding prose after the marker:

```text
<!-- HomericIntelligence:review-finding:v1 exchange=<exchange-id> id=F-NNN -->
<finding text>
```

The carrier body and visible content parsed cleanly and extracted with the expected
state digest. Publication readback confirmed the review state, the head commit, the
body bytes, the inline comment path, side, line, and marker text. The readback did
not compare marker line position.

## Observed failure

The nonterminal label-delivery step rejected the published exchange. The exact
rejection text was:

```text
The Athena review-finding marker is not final.
```

The delivery helper verifies each published inline finding root against the expected
marker and requires that marker to be the final top-level line of the comment body.
A first-line marker is a top-level line and passes the Markdown parser, but it is not
the final line.

## Recovery limits

The published records are immutable to the toolchain. Every recovery path was
attempted or checked and failed or was unavailable:

| Recovery path | Result |
| --- | --- |
| Delete the review | Rejected: a submitted review cannot be deleted. |
| Delete the inline comments | Removes the expected anchor roots; the published batch no longer matches the expected anchor set. |
| Edit the comment or review body | Fails the immutability checks that every later delivery verifies. |
| Dismiss the review | Fails carrier-immutability checks. |
| Publish a second review with the same state | Duplicate state carriers. |
| Publish a different state at the same head | Conflicting carriers. |
| Requirements reframe | Not available: requirements did not change, so the reframe preconditions do not hold. |
| Format-only inline-root repair | Bound to one fixed historical record only; it does not generalize. |

Any later terminal delivery re-verifies the round-1 batch, so the label-delivery lane
stays blocked for the whole exchange. No label write occurred: helper verification
precedes mutation.

## Continuing the content lane

The next reviewer round was still published at the current head and read back
byte-identically. That round introduced zero new anchorable findings, so its inline
comment batch was empty and carried no marker-placement risk. The exchange reached
its terminal content state, and the label and thread ledger were routed to a human
with label permission.

## Pre-publication check

For each inline comment body, before the single atomic review request:

1. Confirm the body contains exactly one finding marker.
2. Confirm the final non-empty line of the body is that marker.
3. Confirm the body still passes the strict Markdown parser used by the helper, so
   the marker is a top-level line and not inside an open block.
4. After publication, read back the exact body bytes and re-check items 1 and 2.

## Related failure

A marker can be on a top-level line and still be unpublishable when an earlier bare
angle-bracket placeholder leaves an open HTML block; see
[review-inline-comment-body-markdown-parity.md](review-inline-comment-body-markdown-parity.md).
That rejection happens before any forge write and is repairable. The placement
rejection described here is only checked after publication for this toolchain, which
is why it is not recoverable.
