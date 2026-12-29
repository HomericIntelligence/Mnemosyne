# Notes: Review Exchange Authority Payload Derivation

Privacy-safe supporting detail for `review-exchange-authority-payload-derivation`.
Identifiers from the source incident (repository, pull request, review, account, and
digest values) stay out of this record. Git provenance keeps the authoring context.

## Source case

A derivation-only pass on an open pull-request review exchange in a main-to-production
promotion workflow. The task was to extract, verify, and reduce every carrier, determine
the reducer gating, and compute the exact human reframe authority payloads for each
candidate requirement selection, with zero forge writes.

The exchange had one accepted state carrier (round 1, `awaiting_author`, `NO-GO`, one
open major required finding) and one later report-only prose review with no carrier
marker. The head and base matched the state's artifact binding and the live reviewed-scope
digest, so the artifact was not stale. There were no authority records on the forge.

## Observations

### Exact body bytes and the read shadow

- The raw forge review JSON carried the body at 37,933 bytes, ending with the closing
  fence and one final line feed (`...\n```\n`).
- A CLI JSON field extractor (`gh api .../reviews/<id> --jq .body`) appended one line feed
  to its output (37,934 bytes, ending `...\n```\n\n`). Feeding that output to the strict
  carrier extraction exited 1 with `The review-exchange JSON fence is malformed or not final`.
- Re-reading the raw JSON response and writing the body field with Python (no formatter,
  no newline translation) extracted with exit 0.
- Consequence: the stored carrier was valid; the recovery is a raw read, not a repair of
  the published body.

### Chain proof

- `verify` on the extracted envelope exited 0 and returned the same state digest as the
  published envelope.
- `reduce` with `previous: null` and the state's genesis event reproduced the published
  state digest byte-exact.
- Replaying the same genesis event against the published state returned status `replayed`
  with the same digest.

### Visible-content digest arithmetic

- The renderer produces `<visible_content>` + `"\n\n"` (when the visible content is
  non-empty) + the marker line + the payload fence.
- The bytes before the marker ended with three line feeds: the visible content's own
  final line feed plus the two-line-feed separator.
- `rstrip("\n")` on the prefix removed all three and produced a digest that did not match
  the envelope's bound `visible_content_sha256`.
- Removing exactly the final two line feeds (`prefix[:-2]`) reproduced the bound digest.
- The earlier recommendation to strip every trailing line-feed byte matches only when the
  visible content has no trailing line feed of its own.

### Dry-run gating probes (reducer, no forge write)

| Probe | Event | Exit | Result |
| ------- | ------- | ------ | -------- |
| Reviewer round 2 from `awaiting_author` | reviewer assessment | 1 | `The exchange is not awaiting a reviewer assessment.` |
| Author response answering the finding at the current head | author response | 0 | phase `awaiting_reviewer`, next action `review_assessment`, round unchanged, verdict `NO-GO`, decision reason `author_answered` |
| Reframe with the retained requirements digest | reframe | 1 | `A reframe must bind a new requirements identity.` |
| Human decision `accept_risk` with no author risk request | human decision | 1 | `Risk acceptance must answer an author risk request.` |
| Human decision `select_closure` with a new condition | human decision | 0 | phase `awaiting_author`, next action `author_response`, round unchanged, decision reason `authority_selected_closure`, finding state `still_present` |

The only accepted reviewer event recorded `stop_reason: null`; the reducer-derived
decision reason was `required_findings`, not a stop reason. The decision-required gate
and the pre-round-5 author-refresh hatch were therefore not in play: the state was
`awaiting_author`, and the hatch requires `phase=decision_required` plus a recorded
`stop_reason` equal to `replacement_blocker`.

The surface workflow accepts a human decision only while the retained artifact revision
equals the current head and the retained artifact digest equals the live reviewed-scope
digest. Here the retained revision equaled the current head and the retained digest
equal to the live reviewed-scope digest, so a human decision could land lawfully at that
head (in contrast to a stale-head state, where the workflow stops before reduction).

### Candidate requirement selections (strict collector)

- Empty set: exit 0; the live digest equaled the retained digest, so a reframe with it
  failed the reducer as recorded above.
- One open candidate issue: exit 0; live digest differed from retained.
- Another open candidate issue: exit 0; live digest differed from retained.
- Both open candidate issues: exit 0; live digest differed from retained.
- Any selection containing a closed issue: exit 1 with
  `GitHub returned incomplete linked issue requirements.` (four selections tested; all
  failed the same way). Closed issues cannot be live requirement bindings.

### Candidate record pre-validation

Three candidate reframe records (one for each passing selection) were written as
canonical JSON bodies. Each dry-run reframe event reduced with exit 0 (fresh exchange id,
prior null, supersedes equal to the derived state digest, decisions empty, superseded
exchange ids equal to the prior exchange identity, live artifact binding, live scope).
Each canonical record body passed `verify_authority_record_for_state(record_body,
receipt, resulting_envelope)` with a placeholder receipt reference and the canonical body
digest as `sha256`.

### Freshness check

Every record stream was enumerated against a stated cutoff date: reviews, issue
comments (none existed), inline review comments, timeline and label events, check runs on
the bound head, and both refs. All records predated the cutoff; candidate issue update
times also predated it, and all digests were recomputed live.

## Privacy check

No repository or product names, accounts, pull-request or review identities, issue
numbers, internal paths, hosts, or exact digest values appear in this note or the main
entry. All described mechanics are protocol-level behavior of the public review-exchange
helper contract.

## Related entries

- `review-exchange-head-refresh-carrier-repair` — carrier repair, digest conventions, and
  moved-head recovery branches.
- `github-authority-receipt-resolution` — receipt surfaces and identifier forms.
- `forge-exact-byte-comment-publication` — exact-byte write and readback discipline.
