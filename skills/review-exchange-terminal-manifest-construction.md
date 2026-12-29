---
name: review-exchange-terminal-manifest-construction
description: "Build a terminal-delivery closure manifest in the verified dependency order — deterministic ledger first, visible-content digest before reduce, render, canonical JSON — so the designated terminal delivery helper accepts it. Use when: (1) a review flow routes a terminal-eligible round through a designated terminal delivery helper that consumes a closure manifest, (2) the helper rejects the manifest with an input-validation error such as an uncanonical JSON form, a visible-ledger mismatch, or a published-review identity that is not a GraphQL review node ID, (3) you must decide what belongs in the terminal visible content and which digest to bind in the reduce event, (4) the ledger, the state digest, and the entry set are mutually dependent so each rebuilding pass changes the digest again, or (5) you must distinguish a pre-publication input rejection (fix and resubmit) from a structural carrier-history rejection (no input repair exists) or a publication-state wedge (do not retry), or (6) a history rejection reports that a published anchor manifest does not match immutable source and you must decide whether the defect is in pending input or in the immutable carrier. Use also when: (7) the terminal round itself raises new findings that must be partitioned out of the closure entries, (8) the terminal visible content must carry an anchor annex after the deterministic ledger, or (9) you must know the exact byte separation the annex parser requires between the ledger and the annex marker. Use also when: (10) the annex base anchor may not equal the git merge base: bind it to the review record's base commit. Use also when: (11) the prepare mode returns a manifest template whose state and terminal visible content are empty and the deliver mode rejects each intermediate wrong form before it publishes anything. Use also when: (12) a terminal carrier already exists at the current head from an interrupted or externally completed delivery, and you must build the manifest state from the exact original published envelope so the helper adopts that record instead of publishing a duplicate terminal carrier, or (13) a published carrier in the verified chain carries an anchor annex and the new carrier carries none, so the delivery still needs the anchor source. Use also when: (14) an authoritative reframe supersedes an earlier exchange whose finding threads still remain open, and you must close those threads with prior-exchange closure entries that carry the withdrawn disposition, the canonical reframe closure evidence, the prior stored finding disposition, and the reframe authority receipt."
category: tooling
date: 2026-10-28
version: "1.10.0"
user-invocable: false
tags:
  - pr-review
  - review-exchange
  - terminal-delivery
  - closure-manifest
  - deterministic-ledger
  - canonical-json
  - visible-content-digest
  - input-validation
  - carrier-history
  - safe-retry
  - terminal-introduced-findings
  - anchor-annex
  - anchor-location-reproducibility
  - anchor-base-binding
  - graphql-review-node-id
  - published-review-identity
  - resume-existing-terminal
  - exact-envelope-bytes
  - duplicate-terminal-carrier
  - historical-anchor-source
  - reframe-closure
  - withdrawn-disposition
---

# Review Exchange Terminal Manifest Construction

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-28 |
| **Objective** | Deliver a terminal reviewer state through the designated terminal delivery helper on the first accepted submission. |
| **Outcome** | Operational rule derived from one live terminal GO delivery. Hand-written visible prose and a pretty-printed manifest were rejected by fail-closed input guards. Inputs rebuilt in the verified order were accepted, and the helper published the terminal carrier and the exclusive terminal label. A second delivery verified one more rejection class: a structural carrier-history rejection that no input repair can clear. A third delivery verified a self-referential case: the ledger, the state digest, and the entry set are mutually dependent, so the manifest converges by iteration and not by chained manual edits. A fourth delivery verified the terminal-introduced partition and the anchor annex: findings raised in the terminal round itself do not enter the closure entries, and supplementary anchor bytes ride after the ledger in an annex that the helper splits before its equality check. A fifth delivery verified the same class on a nonterminal state carrier: a no-go delivery binding a published proof review and an anchor annex was withheld twice at pre-publication input validation with no forge mutation, then accepted unchanged except for two corrected inputs — the published-review identity must be the GraphQL review node ID, and the anchor source must be supplied when the carrier carries a published annex. A sixth delivery verified the annex byte separation on an authoritative reframe exchange: one empty line must separate the ledger from the annex marker line, because the marker must start a top-level Markdown line for the annex parser to accept it. A seventh delivery verified the annex base binding: the annex's base anchor must equal the review record's bound base commit, not the git merge base; the mismatch was a safe pre-publication rejection. An eighth delivery verified anchor-location reproducibility: a terminal GO was withheld because the immutable round-1 carrier's anchor could not be rebuilt from a range state location, and no resubmission cleared it. A ninth case verified the resume branch: when a published terminal carrier already exists at the current head, the helper adopts it by exact rendered-body bytes; a manifest state in the normalized envelope form differed from the published original by the schema-version digit, so the helper missed the adoption match, published a duplicate terminal review, and then rejected the run on the two equal state digests. A tenth delivery verified the chain scope of the anchor-source requirement: an anchor annex on a historical round carrier made the anchor source a delivery input even though the terminal carrier carried no annex; one pre-publication rejection that named the immutable source was repaired by supplying a complete repository root as the anchor source. An eleventh case verified reframe closure entries: an authoritative reframe superseded an earlier exchange whose two finding threads stayed open, and the closure entries named the prior exchange and prior state digest, kept the prior stored finding dispositions, carried the withdrawn reviewer disposition, the canonical reframe closure-evidence sentence, and the reframe authority receipt. |
| **Verification** | verified-live in one zero-finding terminal GO delivery (2026-10-22), one adopted-native terminal GO delivery (2026-10-26), one findings-closure terminal GO delivery with a self-referential manifest (2026-10-26), one terminal GO delivery with terminal-introduced findings and an anchor annex (2026-10-26), one nonterminal no-go delivery with an anchor annex whose initial submissions used the wrong published-review identity form (2026-10-28), one reframe terminal GO delivery whose first annex submission abutted the ledger (2026-10-31), one terminal GO delivery whose anchor source first bound the merge base instead of the review record's base commit (2026-10-31), and one terminal GO delivery withheld by a historical carrier whose state location was a range and whose annex named one exact line (2026-11-01). Single-case evidence for each class; the invariants follow from deterministic fail-closed validation. One resume attempt around an existing current-head terminal carrier (2026-10-08) was observed live: the normalized manifest envelope missed the published original by one byte, the helper published a duplicate terminal review, and post-publication verification rejected it with the duplicate-state error; the adoption rule follows from the helper's exact-body match. One terminal GO delivery whose verified chain carried a historical round carrier with an anchor annex while the new carrier carried none was rejected pre-publication for the missing anchor source and delivered after the source was supplied (2026-10-31). One terminal GO delivery for an authoritative reframe exchange (2026-10-31) closed two prior-exchange threads through withdrawn closure entries that named the prior exchange and prior state digest, kept the prior stored finding dispositions, and carried the canonical reframe closure-evidence sentence and the reframe authority receipt; the helper resolved all five threads, applied the exclusive terminal label, and read back zero pending. |

## When to Use

Use this skill when these conditions apply:

- A review flow routes a terminal-eligible round (GO state, findings resolved) through a designated terminal delivery helper that consumes a schema-identified closure manifest.
- The helper rejects a manifest before publication with an input-validation error. Examples: the file is not canonical JSON; the terminal visible ledger does not match its manifest entries; a published-review identity is the decimal database review identifier instead of the GraphQL review node ID.
- You must decide what text goes into the manifest's terminal visible content field, and which digest goes into the reduce event's visible-content digest.
- You must classify a rejection: a pre-publication input rejection (fix the input and resubmit), a structural carrier-history rejection (no input repair exists; select a recovery under owner authority), or a publication-state wedge (stop; apply wedge recovery rules).
- A round-1 carrier adopted legacy review findings as `native:<provider-identifier>` identities, and the helper now rejects terminal delivery with an error that names an adopted native finding.
- The manifest has closure entries whose recorded state digest is the terminal digest itself, and every repair pass changes that digest again.
- The terminal review itself raises new findings (for example nonblocking findings on inline threads), and you must decide whether they enter the closure entries or a separate manifest partition.
- The terminal visible content must carry an anchor annex (supplementary anchor content) in addition to the deterministic ledger, and you must decide where the annex goes and which bytes the reduce digest binds.
- The terminal visible content carries an anchor annex, and you must decide which base commit the annex's base anchor binds.
- A terminal carrier already exists at the current head (from an interrupted delivery, another delivery session, or a completed earlier delivery), and you must complete the delivery without publishing a second terminal carrier.
- A published carrier in the verified chain carries an anchor annex, and the new delivery's carrier carries none; the helper still requires the anchor source.
- An authoritative reframe supersedes an earlier exchange whose finding threads still remain open, and the terminal closure manifest must close those threads from the prior exchange.

The publisher-routing decision and wedge recovery are a different rule. See References.

## Verified Workflow

### Quick Reference

```text
1. Compute the deterministic terminal ledger with the terminal helper's own
   generator (binding, ordered closure entries). Never write it by hand.
2. Hash the exact ledger bytes into the reduce event's visible-content digest.
   Then reduce, then render. This order is mandatory: the state binds the digest.
3. Put the same exact ledger bytes in the manifest's terminal visible content;
   the helper compares for equality, so do not extend them.
4. Serialize the manifest as canonical JSON (sorted keys, minimal separators),
   then deliver.
5. If entries record the terminal digest, steps 1-4 are circular. Iterate to a
   fixed point before delivery; do not chain manual digests.
6. An input-validation rejection is pre-publication: fix the input and
   resubmit. One form of this class is a published-review identity in the
   wrong form: supply the GraphQL review node ID (PRR_...), never the decimal
   database review identifier.
7. A rejection that names an adopted native finding is structural: no input
   repair exists; see the structural class below.
8. Findings raised in the terminal round itself go in the manifest's comments
   and summary finding partitions, not in the closure entries. The helper's
   anchor proofs verify the partition.
9. An anchor annex is the final section after the ledger. One empty line
   separates the ledger from the annex marker line: the marker must start a
   top-level Markdown line. The helper splits the annex before the
   ledger-equality check, but the reduce digest binds the ledger bytes plus
   the separator plus the annex bytes.
10. Give each anchorable finding one precise coordinate, and use that same
    string in the state location and in the anchor-manifest input. The helper
    rebuilds a historical annex from the state locations, so a range location
    cannot reproduce an inline entry.
10. Bind the annex's base anchor to the review record's bound base commit —
    the base ref commit the forge recorded for the pull request at bind time —
    never the git merge base.
11. If a terminal carrier already exists at the current head, put the EXACT
    ORIGINAL published envelope in the manifest `state` — the carrier-fence
    JSON as published, not the normalized envelope that extraction returns —
    and compare your rendered terminal body with the published review body
    (allow one trailing line feed) before delivery. A byte mismatch makes the
    helper publish a duplicate terminal carrier.
12. Supply the anchor source when any published carrier in the verified chain
    carries an anchor annex, even if the new carrier carries none. The source
    is a complete, non-shallow repository root that holds each annex's pinned
    base and head objects. The rejection that names the immutable source is
    pre-publication.
13. When an authoritative reframe supersedes an earlier exchange, close its
    still-open threads with closure entries from the PRIOR exchange: prior
    exchange id, prior state digest as `finding_state_sha256`, terminal digest
    as `superseding_state_sha256`, the prior stored `finding_disposition`,
    reviewer disposition `withdrawn`, the canonical reframe closure-evidence
    sentence, and the reframe authority receipt. These entries are not
    self-referential: compute the ledger once.
```

### Prepare-then-fill procedure

Use this order for a terminal GO. Each step depends on the step before it.

1. Prepare the manifest. The prepare mode returns a template. Its `state` field is `null`, its `terminal_visible_content` is the empty string, and its `entries` cover every Athena-owned open thread with empty disposition fields.
2. Resolve the open threads. A thread that the current exchange does not track has no answerable finding, and a terminal state cannot accept an author response. Publish one evidence comment that cites the fix, then resolve the thread once.
3. Re-prepare the manifest. `entries` is now empty for a closed thread set. Compute the deterministic ledger with the helper's own generator using that binding and those entries.
4. Hash the exact ledger bytes into the reduce event's visible-content digest. Then reduce, then render.
5. Fill the template: set `terminal_visible_content` to the exact ledger bytes and `state` to the complete rendered envelope. Serialize as canonical JSON.
6. Deliver. Pass no requirement-issue flags, because those flags belong only to prepare mode.

If the artifact scope changes after a reduce, collect the live scope again and bind the new digest in a new assessment.

### Reframe closure entries for a superseded exchange

An authoritative reframe starts a new round-1 exchange from the live snapshot. The prior exchange's finding threads can still be open. The delivery closes those threads through closure entries that bind the supersession. Do not resolve them by hand first.

For each still-open thread of the prior exchange, write one entry from the prior exchange and the prior state:

- `finding_exchange_id` and `origin_review_head_oid` name the prior exchange and its carrier head. `origin_comment_id`, `thread_id`, and `conversation_sha256` identify the thread and its conversation.
- `finding_state_sha256` is the prior state envelope digest. `superseding_state_sha256` is the terminal state envelope digest.
- `finding_disposition` is the prior state's stored disposition for that finding. Copy it from the prior state; do not use the prepare-template prefill, which marks a suggestion finding as `required`.
- `reviewer_disposition` is `withdrawn`.
- `closure_evidence` has one element: the canonical reframe sentence that the helper derives from the superseded state, of the form "the requirements in state DIGEST were authoritatively reframed", where DIGEST is the prior state digest in backticks.
- `authority_receipt` is the reframe authority receipt. The author fields stay null.

Findings that the reframe round raises are terminal-introduced findings. They go in the comments and summary partitions, not in these closure entries.

These entries carry the prior state digest, not the terminal digest, so the ledger is not self-referential: compute it once from the entries with the helper's generator, bind its bytes into the reframe event's visible-content digest, then reduce, render, and deliver. The helper resolves the covered threads at delivery.

### Wrong-form rejection classes

A deliver-mode rejection is typically a wrong form, not a defect. Each one is pre-publication: nothing was written, and the corrected input is the whole fix. Probe them in this order:

- requirement-issue flags supplied to deliver mode;
- the prepared template not serialized as canonical JSON;
- `state` left `null` (the field needs the complete state envelope);
- `state` set to the bare state record (the field needs the envelope with `state_sha256`);
- `terminal_visible_content` left empty (the field needs the exact ledger bytes);
- the reduce event bound a different visible-content digest than the ledger;
- the state bound an earlier scope digest than the retained one.

One wrong form is not rejected before publication: a normalized `state` envelope when a terminal carrier already exists at the current head. The helper misses the existing record and publishes a duplicate terminal carrier; see "Resuming an existing terminal carrier" below.

### Resuming an existing terminal carrier

The helper completes an interrupted or externally completed delivery by adopting an existing terminal COMMENT review at the current head. Its adoption gate is an exact body comparison: it renders the terminal review body from `terminal_visible_content` and the manifest `state` envelope, then selects only a published review whose body equals those bytes. It next verifies the complete carrier chain.

Extraction returns the normalized envelope: a schema-1 original comes back with `schema_version` 2. The published carrier still holds the original form. A manifest `state` that uses the normalized envelope renders a body that differs from the published body by the `schema_version` digit. The adoption gate then finds no match, and the helper does not reject the input: it publishes a second terminal review, and its post-publication history verification rejects the run with "A reviewer round has duplicate reviewer state messages." Two immutable reviews now carry one state digest, so the whole-history duplicate-state scan rejects every later delivery on the artifact.

Before delivery, when a terminal carrier already exists at the current head:

1. Read the exact original envelope from the published review body (the JSON inside the carrier fence), or take the original envelope from the helper's `extract_carrier_pair`.
2. Put that original envelope in the manifest `state`. Do not substitute the normalized envelope from `extract`.
3. Render the candidate terminal body from the manifest and compare it with the published review body returned by the forge API. Allow at most one trailing line feed on the API body. Equal bodies mean the helper adopts the published review and resumes only the remaining label and thread steps without a new publication. A mismatch means stop and correct the envelope form before calling delivery.

If a duplicate publication already happened, do not retry delivery and do not edit or dismiss a carrier. The recovery is a whole-history record repair under owner authority (see [github-pr-review-record-void-repair](github-pr-review-record-void-repair.md)).

### Suggested Approach

1. Decide the publisher before this rule applies. Once the terminal round is routed to the designated helper, build its inputs in dependency order. The helper derives the visible terminal ledger deterministically from the binding and the ordered closure entries; hand-written prose cannot match it. Call the helper's own ledger generator, treat the output as opaque bytes, and reuse the identical bytes wherever the ledger is required.
2. Respect the digest order. The render step refuses a carrier whose visible-content digest does not equal the digest bound in the reduce event. So: compute the ledger, hash it, write the digest into the reduce event, reduce, render. Any edit to the visible content after reduce invalidates the state; recompute the ledger and reduce again.
3. Serialize the manifest file in the canonical byte form the exchange defines: UTF-8 JSON, sorted object keys, minimal separators. A pretty-printed document parses as JSON but fails the byte-level canonical-form check. When the serializer escapes non-ASCII characters by default, disable that escaping so the output is raw UTF-8: an escaped form parses as the same JSON but is a different byte form.
4. Check the helper's interface details against its actual signature. The positional argument is the review identity (number or URL), not a mode word. Requirement-issue flags belong to manifest-preparation mode, not to response-manifest delivery. When importing the helper in-process, reproduce its script entry-point module context so the helper's own module fallback resolves. When a delivery mode asks for the identity of an already-published review — for example the state-carrier proof review that a nonterminal no-go delivery binds — pass the GraphQL review node ID (form `PRR_...`), never the decimal database review identifier. The helper rejects a wrong form at pre-publication input validation and publishes nothing, so the identity fix is the only change a resubmission needs.
5. Triage rejections by class. An input-validation rejection proves nothing was published: correct the input and resubmit; retries are safe. A rejection that names a conflicting terminal review or a nonforking chain is a publication-state wedge: stop and apply the wedge rules; do not fix-and-retry. A rejection that names an adopted native finding is a third class, a structural carrier-history rejection: no input repair exists, and recovery acts on how the helper resolves the published carrier history. See the next subsection.

### Self-referential ledger and fixed-point convergence

The ledger build order becomes circular when the closure entries carry the terminal state digest. The helper hashes every entry into the visible ledger, and it removes a digest field only when that field already equals the current terminal digest. The terminal state, in turn, hashes the visible content, and the visible content is the ledger. Thus each pass over these three values can change the next one:

```text
ledger digest  <-  entries, including their state digest
state digest   <-  visible-content digest, which is the ledger digest
entry digest   <-  state digest
```

Chained manual repair does not converge. If you write a digest by hand, recompute the ledger, then re-reduce to bind the new ledger bytes, the terminal digest changes, so the entries and the ledger change again. Each hand edit starts a new cycle and no edit is final.

Resolve the cycle by iteration to a fixed point:

1. Hold the non-derivable inputs fixed: the prior state envelope, the assessment event with its findings and responses, the entry fields other than the state digest, and the requirements binding. Also fix the closure evidence and the author fields, because they are hashed too. Re-derive them from the verified state, not from memory: for a resolved finding, the closure evidence is the reviewer response evidence, not the author answer evidence.
2. Seed the visible content with the ledger from the current entries.
3. In one pass, hash the visible content into the event, reduce, set every entry's state digest to the reduced terminal digest, and recompute the ledger from those entries with the helper's own generator.
4. Compare the recomputed ledger bytes with the seed. If they are equal, you have the fixed point: write that ledger as the manifest terminal visible content and deliver.
5. If they differ, replace the seed with the recomputed ledger and repeat from step 3. Two passes usually suffice when the entry set is stable: one pass fixes the digests and one confirms them.
6. Confirm acceptance with the helper's own closure validator before delivery. It recomputes the ledger and checks every entry against the verified threads, so its acceptance is the proof of the fixed point.

Do not attempt to break the cycle by excluding an entry or by pasting a digest. Both actions change the hashed entry set, which restarts the cycle.

### Terminal-introduced findings and the anchor annex

The closure entries close findings that the exchange already tracks. A terminal review can also raise new findings in the terminal round itself, for example nonblocking findings recorded as new inline threads. These findings have no prior carrier history to close, so they do not enter the closure entries. They go in the manifest's separate partitions: the comments partition carries the response to each new thread, and the summary finding partition carries the summary finding identities. The helper verifies this partition with its anchor proofs before delivery, so a wrong partition fails pre-publication. At delivery the helper publishes the one terminal comment carrier, generates the responses to the new threads from the comments partition, resolves those threads, and applies the exclusive terminal-state label.

The terminal visible content can also carry an anchor annex: supplementary anchor content after the deterministic ledger. The annex is the final section. One empty line separates the ledger from the annex marker line, and the marker must start a top-level Markdown line: the annex parser and the ledger-equality split both key on the blank-line-separated marker, so an annex that abuts the ledger fails pre-publication. The helper splits the annex before its equality check, so the ledger part still compares equal to the deterministic ledger. The reduce-event state digest binds the full bytes, ledger plus separator plus annex. Build in this order:

1. Compute the deterministic ledger with the helper's generator.
2. Append one empty line, then the annex marker line, then the annex. Never place annex bytes before the marker: the split starts at the marker, so anything before it compares as ledger and fails the equality check. Never omit the empty line: the parser reads top-level Markdown lines and cannot accept a marker that continues the ledger's last line.
3. Hash the combined bytes (ledger, separator, marker, and annex) into the reduce event's visible-content digest. Then reduce, then render.
4. Pass the annex source to the delivery helper with its anchor-source option, so the delivery binds the same annex bytes that the digest binds.

Bind the annex's base anchor to the review record's base commit — the base ref commit the forge recorded for the pull request at bind time — never to the git merge base. The two commits differ whenever the base branch has advanced past the branch point. The helper compares the annex base against the review record's binding at pre-publication input validation and rejects a mismatch with an error such as `The pending publication anchors have a different base.`; it publishes nothing, so the corrected submission is a safe retry. The base anchor is part of the annex bytes, and the reduce digest binds the full bytes, so the repair re-derives the anchor source and the annex bytes, rebinds the combined digest, re-reduces, re-renders, and rebuilds the manifest — a manifest-only edit cannot converge.

A later delivery of the same exchange needs the anchor source even when its own carrier carries no annex. The helper re-verifies the publication geometry of every carrier in the verified chain, so an annex on a historical round carrier makes the anchor source a delivery input. The helper rejects the missing source at pre-publication with an error such as `Publication anchor proof failed: Publication anchor verification requires immutable source.` and publishes nothing; the source is the only change the resubmission needs. Supply a complete, non-shallow repository root that holds each annex's pinned base and head objects in the chain. If a pinned object belongs to a rewritten lineage, materialize it in the source before delivery. If the helper still cannot regenerate a published annex after the source is supplied, the defect is in the immutable carrier; see the structural case below.

### Structural carrier-history rejection

Round-1 carriers can adopt legacy review findings as `native:<provider-identifier>` identities, recorded with legacy markers of the form `exchange=<record> id=<F-NNN>`. When the helper did not derive the verified chain from that record, it rejects terminal delivery at preflight with an error such as `An adopted native finding has no unique matching review root: <selector>`, where the selector is the native identity. No manifest, digest, ordering, or ledger repair exists, because the rejection binds to published carrier history and not to pending input. Rebuilding and resubmitting the same content only repeats the identical error. A structural rejection can also mask later input-validation failures: only after the history resolution succeeds do the downstream input checks run.

Discriminate before you act:

- Input-validation errors name a malformed or mismatched pending input: JSON form, closure ledger, digest, or event shape. Fix the input and resubmit.
- Structural carrier-history errors name an adopted native finding, or a published anchor manifest the helper cannot regenerate. The repair extends verified-history resolution or needs a helper-owner decision.
- Wedge errors name a conflicting terminal publication or a non-forking continuity break. Apply the wedge rules.

A published anchor manifest that the helper cannot regenerate is structural, but its error reads like an input mismatch. The helper rebuilds each historical carrier's annex from the finding locations in that carrier's state and compares the result to the published annex, so those locations must be the same precise coordinates the annex names. If a state records a range while its annex names one exact line in that range, the rebuild classifies the finding as a summary location, the comparison to the published inline entry fails, and the helper reports the annex as not matching immutable source. No manifest, ledger, or digest repair exists: the pending input is already correct and the defect is inside the immutable carrier.

Confirm the diagnosis before you hold:

1. Extract and parse the published annex as canonical JSON.
2. Regenerate the manifest twice against the same anchor source: from the carrier's state locations, then from the coordinates the annex names.
3. State-derived summary entries plus a coordinate-derived byte-exact match mean a defective carrier. Equal base, head, merge base, and both hunk digests confirm that only the location form differs.

Do not edit the published carrier, and do not relax the verifier: a validation bypass is not a repair. Hold the exchange, record the error and both rebuild results, and route the carrier format to the helper owner.

With owner authority for a helper extension, recover a claimed-markers case:

1. Preserve the stock helper byte-exact and record its checksum.
2. Extend only the resolution of legacy round-1 markers: accept a marker whose claimed identity is not used by the verified derived chain. Keep strict provenance for every marker the chain claims.
3. Rebuild the deterministic ledger so that it includes the adopted native findings as native-identity entries, regenerate the manifest, and re-reduce with the corrected visible-content digest.
4. Deliver with the patched helper. Then re-run the same input against the delivered state and require the idempotent already-delivered result.
5. Re-verify the delivered exchange with the stock helper. If the stock helper fails preflight, record the exact divergence and route the extension to the helper owner so later exchanges do not need the patch. Keep the byte-exact backup until the owner accepts the fix.

If the extension is not possible, hold the exchange and escalate through the declared surfaces with the error string and the native and claimed selector identities. Use reframe only on a real requirements delta. Never edit the published carrier history, and never retry an unmodified submission.

### If a step is unavailable

- An exchange generation without a deterministic-ledger binding: this rule does not apply. Record which visible-content convention the flow uses before the terminal round.
- No usable in-process import: run the helper's command-line entry point to produce inputs instead of importing its functions.
- A validation error not covered here: treat it as input construction until proven otherwise. Confirm with the forge readback that nothing was published before you resubmit.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Hand-written prose as terminal visible content | Composed a detailed assessment report and used it as the manifest's terminal visible content | The helper rejected it: the terminal visible closure ledger does not match its manifest entries. The published body is deterministic over the binding and entries; prose cannot match | Generate the ledger with the helper's own generator. Detailed prose belongs in the user-facing report, never in the terminal visible content |
| Digest bound to prose before the ledger decision | Hashed the prose into the reduce event's visible-content digest, then learned the published body must be the deterministic ledger | The reduce output bound the wrong digest; continuing would fail at render or delivery. The fix required a new reduce with the correct digest | Compute the ledger first and bind its digest; the reduce event is not the place to discover the visible content |
| Prose prefixed to the ledger in the terminal visible content | Appended the deterministic ledger below the reviewer assessment report and used the combination as the terminal visible content | The helper rejected it: the terminal visible closure ledger does not match its manifest entries. The comparison is equality, not a suffix test, so any prose before the ledger fails it | The terminal visible content must be exactly the ledger bytes. The assessment report is a separate publication, not part of this field |
| Chained manual digest repair on a self-referential manifest | Wrote a corrected closure digest, recomputed the ledger, re-reduced to bind the new bytes, then set the entry digests to the new state digest | Every pass changed the terminal digest, so the entries and the ledger changed again. Each submission repeated the ledger-mismatch or evidence-mismatch rejection with a different digest | Iterate to a fixed point: re-derive the ledger from the recomputed entries in one pass and repeat until the bytes stop changing. Do not chain hand edits |
| Pretty-printed manifest JSON | Wrote the closure manifest with indentation for readability | The helper rejected it: the response manifest is not canonical JSON. It enforces the exchange canonical byte form, not JSON parseability | Serialize the manifest with the exchange canonical encoder (sorted keys, minimal separators) before delivery |
| Mode word as positional argument | Passed a mode word as the helper's positional argument | The parser treated the word as the review identity and failed | Read the helper's actual argument signature; the positional argument is the review identity (number or URL) |
| In-process import without entry-point context | Imported the helper module directly to reuse its ledger generator | A package-relative import failed in-process although the script entry point worked | Reproduce the script's module-loading context (empty package context) when importing, or use the command-line entry point |
| Rebuild and resubmit after a rejection that names an adopted native finding | Rebuilt the deterministic ledger with the adopted findings included, regenerated the manifest, and re-reduced with the corrected visible-content digest | The helper repeated the identical unique-review-root error at preflight, before any input check | The rejection binds to published carrier history, not to pending input; classify the rejection before you repair, or the fix-and-resubmit loop never ends |
| Editing the legacy markers on the published round-1 carrier | Considered rewriting the adopted-finding markers so the helper would accept them | Published exchange history is immutable under the exchange integrity rules | Repair verified-history resolution in the helper under owner authority; never rewrite published history |
| Supplementary anchor content merged into the ledger body without the annex marker | Combined reviewer prose and anchor content with the deterministic ledger in the terminal visible content, without the annex marker structure | The helper rejected it: the terminal visible closure ledger does not match its manifest entries. The helper splits an annex only after its marker; unmarked extra bytes compare as a ledger mismatch | Put supplementary anchor content after the annex marker as the final section, hash the combined ledger-plus-annex bytes into the reduce digest, and pass the annex source to the delivery helper |
| Annex abutting the ledger without an empty line | Appended the annex marker directly after the ledger's last line | The helper rejected it before publication: the annex parser reads top-level Markdown lines and cannot accept a marker that continues the ledger's last line | Separate the ledger and the marker with one empty line, then hash the combined bytes (ledger, separator, marker, annex) into the reduce digest |
| Author response to a fixed legacy thread | Tried to record the already-fixed old-head finding as an author answer so the terminal round could close it | The reducer refused: no carrier of the current exchange records that finding, and a terminal state cannot accept an author response | When the current exchange does not track the thread, flush it directly under explicit manager authority with a linked evidence comment, then deliver a clean terminal round at the same head |
| Deliver a prepared manifest without filling it | Passed the prepare-mode template to deliver mode, with an empty requirement-issue list, correct canonical form, and a null state | Each submission was withheld at pre-publication input validation: the requirement flags were rejected, then the null state, then a bare state record, then empty visible content, then a stale visible digest, then a stale scope digest | Prepare mode returns a template, not a deliverable. Fill `state` with the complete envelope and `terminal_visible_content` with the exact ledger bytes, bind the same ledger digest and the live scope digest in the reduce event, then deliver |
| Decimal database identifier as the published-review identity | Bound the proof review of a nonterminal no-go delivery by its decimal database review identifier | The helper withheld delivery at pre-publication input validation and published nothing: no carrier, no label. The same submission with the GraphQL review node ID and the annex source supplied was accepted and delivered the exclusive state label | The published-review identity is the GraphQL review node ID (`PRR_...`), never the decimal database identifier; a withheld pre-publication rejection publishes nothing, so it is safe to correct and resubmit |
| Rebuilding the terminal manifest against an anchor error that named no pending input | Treated the historical anchor mismatch as an input defect, so rebuilt the ledger, re-reduced, and resubmitted the whole terminal manifest | Every resubmission repeated the identical error at the same preflight check, because the defect was a range location inside the immutable historical carrier and the pending manifest was already correct | Regenerate the historical annex from both the state locations and the annex coordinates before classifying; agreement confirms an input defect, disagreement confirms a structural carrier defect that no resubmission can clear |
| Merge base as the annex base anchor | Built the anchor source with the git merge base of the reviewed head and the base branch as the annex's base commit | The helper withheld delivery at pre-publication input validation: the pending publication anchors have a different base. The review record had bound the pull request's recorded base ref commit, which differs from the merge base once the base branch advances | Bind the annex base anchor to the review record's bound base commit, never the merge base; the annex bytes are hashed into the state digest, so the repair re-derives the visible content and re-reduces the state |
| Normalized envelope as manifest `state` when a terminal carrier exists | Built the closure manifest `state` from the normalized envelope that extraction returns (schema_version 2) while the published terminal carrier held the original schema_version 1 envelope | The adoption gate compares rendered body bytes; the rendered body differed from the published body by the schema-version digit, so the helper did not adopt the existing review and published a duplicate terminal review. Post-publication verification then rejected the run with "A reviewer round has duplicate reviewer state messages.", and the duplicate digest wedged every later delivery on the artifact | Put the exact original published envelope in `state` and compare the rendered body with the published review body (allow one trailing line feed) before delivery. On a duplicate, stop; the recovery is a whole-history record repair under owner authority |
| Terminal delivery without an anchor source because the new carrier carries no annex | Built the terminal manifest per the ledger order; the verified chain contained a historical round carrier with a published anchor annex; no anchor source was supplied | The helper rejected the delivery at pre-publication: publication anchor verification requires immutable source. Nothing was published | The anchor-source requirement belongs to the whole verified chain, not the new carrier; one published annex anywhere in the chain makes the source a delivery input, and the source must hold each annex's pinned base and head objects |

## Results & Parameters

### Configuration

```text
visible content   = terminal helper ledger generator(binding, ordered entries)  # opaque bytes
                  = the exact ledger bytes, never ledger + prose
reduce digest     = sha256(visible content)   # written into the reduce event before reduce
manifest field    = the same visible content bytes
manifest file     = canonical JSON: UTF-8 raw, sorted object keys, minimal separators
                  # disable default non-ASCII escaping in the serializer
closure evidence  = reviewer response evidence for a resolved finding
                  = author answer evidence when no reviewer response exists
                  = original finding evidence otherwise
self-reference    = entries carry the terminal digest
                  -> one pass: hash visible content, reduce, set entry digests,
                     recompute ledger; repeat until the ledger bytes are stable
retry decision    = input-validation rejection          -> fix input, resubmit (safe: pre-publication)
                  = adopted-native-finding root error   -> structural: hold; owner-authorized
                                                             resolution recovery or escalate
                  = historical anchor not reproducible  -> structural: hold; never relax the
                                                             verifier, route the carrier format
                                                             to the helper owner
                  = conflicting-terminal / chain error  -> stop; apply wedge recovery rules
anchor location   = the same precise coordinate in the carrier state and in its annex
                  # the helper rebuilds the annex from state locations; a range
                  # location cannot reproduce an inline annex entry
terminal-introduced = comments partition + summary finding partition
                  # never closure entries; the anchor proofs verify the partition
annex             = final section after the ledger; one empty line between the
                    ledger and the annex marker line (top-level Markdown line)
                  # helper splits at the blank-line-separated marker before the
                  # ledger-equality check; an annex that abuts the ledger fails
annex base anchor = the review record's bound base commit
                  # the base ref commit the forge recorded for the pull request
                  # at bind time, never the git merge base
reduce digest     = sha256(visible content)             # ledger only, no annex
                  = sha256(ledger + separator + marker + annex)
                                                        # when an annex is used
delivery          = pass the annex source with the delivery anchor-source option
historical annex  = the anchor source is a delivery input for every later
                      delivery of the chain    # every carrier in the verified
                                              # chain is re-verified; a missing
                                              # source is a pre-publication
                                              # rejection
review identity   = pull-request number or URL        # positional argument
                  = GraphQL review node ID (PRR_...)  # published-review identity,
                                                      # e.g. a no-go proof review
resume envelope   = exact original published envelope bytes
                  # not the normalized form; the helper adopts an existing
                  # terminal review only by exact rendered-body bytes
resume preflight  = rendered terminal body == published review body
                  # allow one trailing line feed from the forge API
reframe closure   = one entry per still-open prior-exchange thread
                  # finding_exchange_id, origin_review_head_oid = prior exchange
                  # finding_state_sha256 = prior state digest
                  # superseding_state_sha256 = terminal state digest
                  # finding_disposition = prior state's stored disposition
                  # reviewer_disposition = withdrawn
                  # closure_evidence = "the requirements in state <prior> were
                  #   authoritatively reframed."  (digest in backticks)
                  # authority_receipt = reframe receipt; author fields null
                  # prior digest != terminal digest: ledger is not self-referential
```

### Expected Output

- The reduce step accepts the event; the render step produces the state carrier with no digest mismatch.
- The helper publishes exactly one terminal COMMENT carrier at the exact head, applies the exclusive terminal-state label, and closes the authorized fixture set. An independent forge readback shows the published ledger and its closure digest.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal repository review flow | Terminal GO delivery for a single-file installer fix; zero-finding round 1 at the exact head; two manifest submissions rejected on input validation, the third accepted and read back from the forge | [notes](review-exchange-terminal-manifest-construction.notes.md) |
| An internal repository review flow | Terminal GO delivery for a round that adopted legacy findings as native identities; one structural preflight rejection resolved by an owner-authorized helper extension and a rebuilt ledger; delivered at the exact head with the exclusive terminal label and an idempotency re-check (2026-10-26) | [notes](review-exchange-terminal-manifest-construction.notes.md) |
| An internal repository review flow | Terminal GO delivery that closed three findings under the terminal state digest; the manifest converged by fixed-point iteration in two passes after chained manual edits failed; accepted by the helper's closure validator, delivered at the exact head, all threads closed (2026-10-26) | [notes](review-exchange-terminal-manifest-construction.notes.md) |
| An internal repository review flow | Terminal GO delivery carrying findings raised in the terminal round itself: two inline nonblocking threads and one summary finding partitioned into the comments and summary partitions, verified by the anchor proofs; an anchor annex appended after the ledger with the combined bytes bound in the reduce digest; two pre-publication input rejections repaired, delivered with the exclusive terminal label and zero pending threads (2026-10-26) | [notes](review-exchange-terminal-manifest-construction.notes.md) |
| An internal repository review flow | Zero-finding terminal GO delivery at a rebased head: one old-head inline thread whose finding was already fixed, flushed under manager authority; the prepared template converged through six pre-publication rejections and was then delivered at the exact head, the exclusive terminal label applied, auto-merge enabled, and the pull request merged when required checks passed (2026-10-31) | [notes](review-exchange-terminal-manifest-construction.notes.md) |
| An internal repository review flow | Nonterminal no-go delivery binding a published state-carrier proof review and an anchor annex: two submissions withheld at pre-publication input validation with no carrier or label mutation; the accepted submission corrected only the review-identity form to the GraphQL node ID and supplied the annex source, delivered the exclusive state label, and read back clean (2026-10-28) | [notes](review-exchange-terminal-manifest-construction.notes.md) |
| An internal repository review flow | Terminal GO delivery for an authoritative reframe exchange whose visible content carried the ledger plus an anchor annex: one submission rejected because the annex abutted the ledger, the accepted submission added the empty line, rebound the combined digest, and re-reduced; delivered at the exact head with the exclusive terminal label and zero pending threads (2026-10-31) | [notes](review-exchange-terminal-manifest-construction.notes.md) |
| An internal repository review flow | Terminal GO delivery whose anchor source first bound the git merge base instead of the review record's base commit; one withheld pre-publication rejection, repaired with a full state re-reduce from the recorded base commit; delivered at the exact head with the exclusive terminal label (2026-10-31) | [notes](review-exchange-terminal-manifest-construction.notes.md) |
| An internal repository review flow | Terminal delivery attempt on an artifact whose current-head terminal carrier already existed: the normalized manifest envelope differed from the published original by one byte, and the helper published a duplicate terminal review before rejecting it on the duplicate state digest (2026-10-08) | [notes](review-exchange-terminal-manifest-construction.notes.md) |
| An internal repository review flow | Terminal GO delivery whose verified chain contained a historical round carrier with a published anchor annex while the terminal carrier itself carried none; one pre-publication rejection repaired by supplying a complete repository root as the anchor source; delivered at the exact head with the exclusive terminal label and all threads closed (2026-10-31) | [notes](review-exchange-terminal-manifest-construction.notes.md) |
| An internal repository review flow | Terminal GO delivery for an authoritative reframe exchange: two still-open prior-exchange threads closed through withdrawn closure entries that named the prior exchange and prior state digest, kept the prior stored finding dispositions (a suggestion finding kept its suggestion disposition, not the prepare-template required prefill), and carried the canonical reframe closure-evidence sentence and the reframe authority receipt; the helper resolved all five threads, applied the exclusive terminal label, and read back zero pending (2026-10-31) | [notes](review-exchange-terminal-manifest-construction.notes.md) |

## References

- [review-exchange-terminal-carrier-sole-publisher](review-exchange-terminal-carrier-sole-publisher.md) — the publisher-routing decision and wedge recovery. Apply it before this construction rule, and whenever a rejection is publication-state (conflicting terminal review, nonforking chain) rather than input validation.
- [github-pr-review-record-void-repair](github-pr-review-record-void-repair.md) — the whole-history duplicate-state record repair for an artifact that already holds two carriers of one state digest.
- [prematerialize-git-objects-before-fail-closed-verification](prematerialize-git-objects-before-fail-closed-verification.md) — the anchor source must hold every git object that the verified chain binds, including pinned pre-rewrite lineages.
