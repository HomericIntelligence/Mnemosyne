# Notes: review-exchange-terminal-manifest-construction

Supporting evidence for the main skill. Generalized from six live
deliveries; identifiers are omitted under the privacy rules.

## Delivery chronology (2026-10-22)

1. A single-file installer fix completed source review as a terminal candidate:
   zero active findings, grade A, exact-head binding, one linked requirement.
   Human authority explicitly waived reviewer independence for this delivery
   (author self-review), and the waiver was recorded in the user-facing report.
2. The first manifest used a detailed prose assessment as the terminal visible
   content. The terminal delivery helper rejected it: the terminal visible
   closure ledger does not match its manifest entries. The published terminal
   body is a deterministic ledger over the binding and the ordered closure
   entries, not reviewer prose. In this round (zero findings, zero entries)
   the deterministic body was a four-line ledger: verdict, reviewed head, and
   one closure-ledger digest.
3. The prose digest had already been written into the reduce event. The event
   was rebuilt with the ledger digest, reduced again, and rendered again.
   The render step requires the carrier's visible-content digest to equal the
   digest bound in the reduce event, so the re-reduce was mandatory, not
   cosmetic.
4. The second manifest was accepted as JSON but rejected in form: the response
   manifest is not canonical JSON. The helper requires the exchange canonical
   byte form — UTF-8, sorted object keys, minimal separators — not only a
   parseable document.
5. Two interface mismatches cost additional submissions before that: a mode
   word passed as the positional argument (the parser consumed it as the
   review identity), and a requirement-issue flag passed in delivery mode
   (valid only in manifest-preparation mode).
6. The third submission was accepted. The helper published one terminal
   COMMENT carrier at the exact head, applied the exclusive terminal-state
   label, and reported zero pending threads. An independent forge readback
   confirmed the published ledger bytes, the label set, and the head binding.
7. Total cost of the rule violation: two rejected submissions and one rebuilt
   state envelope. No forge publication happened before the accepted
   submission, so every retry was safe.

## Reusing the helper's ledger generator in-process

The deterministic visible content must come from the terminal helper itself,
not from an approximation. Two access patterns worked:

- In-process: load the helper module the way its script entry point loads it.
  The helper selects a package-relative import when it believes it runs inside
  a package and a file-location fallback otherwise. An import harness that
  leaves the module's package context non-empty takes the package-relative
  branch and fails; setting the module's package context to empty takes the
  working fallback branch. Then call the helper's ledger generator with the
  binding and an empty entry tuple for a zero-finding round.
- Command line: when the in-process import is not needed, the helper's
  command-line entry point exercises the same generator.

Treat the generated ledger as opaque bytes: the identical byte string is the
hash input for the reduce event, the manifest's terminal visible content, and
the published body.

## Why construction rejection is a distinct class from a delivery wedge

The sole-publisher rule says: never retry the terminal helper. That rule
covers publication-state rejections, where a same-head terminal state already
exists or the chain must not fork. The rejections in this delivery were
input-validation rejections: the helper proved the input malformed before it
touched the forge. The forge readback showed no review and no label change,
so correcting the input and resubmitting could not fork anything. Applying
the no-retry rule to construction rejections would freeze a delivery that was
one input fix away from success. The safe discriminator is the error class,
checked against a forge readback when in doubt: input validation rejects
nothing-published states; wedge errors name existing published state.

## Structural carrier-history incident (2026-10-26)

1. A maintained review thread's round-1 carrier adopted legacy review
   findings as native identities (`native:<provider-identifier>`). Each was
   recorded with a legacy marker of the form `exchange=<record> id=<F-NNN>`.
   The verified derived chain had not been built from that record.
2. The terminal round reached a GO state with all findings resolved. The
   closure manifest was built in the verified order: deterministic ledger,
   visible-content digest, reduce, render, canonical JSON.
3. The terminal delivery helper (version 0.6.0) rejected the manifest at
   preflight: `An adopted native finding has no unique matching review root`.
   The selector in the error was the native identity of an adopted finding.
   The rejection occurred before any forge write, and a forge readback
   confirmed that nothing was published.
4. A full rebuild — deterministic ledger with the adopted findings included
   as native-identity entries, regenerated manifest, and a re-reduce with the
   corrected visible-content digest — repeated the identical preflight error.
   This confirmed that the rejection is structural: it binds to published
   carrier history, not to pending input.
5. With owner approval, the helper's legacy-marker resolution was extended:
   a legacy marker is accepted when its claimed identity is not used by the
   verified derived chain. Strict provenance was kept for every marker that
   the chain claims. The stock helper was preserved byte-exact, with its
   checksum recorded, before the change.
6. The patched helper accepted the rebuilt manifest and published the
   terminal carrier at the exact head with the exclusive terminal-state label
   and zero open threads.
7. An idempotency re-run of the same input against the delivered state
   returned the already-delivered result, which proves no duplicate
   publication.
8. The stock helper at the same version cannot re-verify the delivered
   exchange: it fails the same preflight. The exact divergence is recorded in
   the delivery artifacts, and the extension awaits routing to the helper
   owner. Until the owner accepts the fix, a stock helper reports the
   delivered exchange as unverifiable.

Ordering observation: the structural preflight ran before the input
checks. A structural rejection can mask later input-validation failures, so
repair order matters: resolve the carrier history first, then re-validate
the inputs.

Ledger-mismatch cross-reference: the rebuilt ledger in step 4 bound the
corrected visible-content digest and passed the visible-content checks once
the patched helper reached them. This confirms that the deterministic-ledger
build order in the main skill does not change under the extension.

## Self-referential ledger incident (2026-10-26)

A findings-closure terminal GO delivery exposed a mutual dependency that the
zero-finding and adopted-native deliveries had not shown. Identifiers are
omitted under the privacy rules.

1. A three-finding round reached a complete GO state. The three review threads
   were to close in the same terminal delivery, so the closure manifest
   carried three entries.
2. During construction, each entry's state digest was pointed at the terminal
   state. The helper hashes every entry into the visible ledger and removes a
   digest field only when the field already equals the current terminal
   digest. The terminal state in turn hashes the visible content, and the
   visible content is the ledger.
3. The first submissions failed with the visible-ledger mismatch. The sequence
   of manual repairs was: write a corrected digest, recompute the ledger,
   re-reduce so the state bound the new bytes, then set the entry digests to
   the new terminal digest. Each step changed a value that an earlier step had
   consumed, so every pass produced a new mismatch with a different digest.
   One intermediate digest was stale on arrival and never matched any state.
4. Two related evidence rules surfaced in the same delivery. The terminal
   visible content must equal the ledger exactly: a reviewer report prepended
   above the ledger failed the same mismatch check. Closure evidence for a
   resolved finding must come from the reviewer response, not from the author
   answer, and that evidence is hashed into the entry, so correcting it also
   moves the ledger.
5. The fix was one iterative pass instead of chained edits. With the prior
   state, the event, the entry fields, the closure evidence, and the binding
   held fixed, each pass hashed the current visible content, reduced, set the
   entry digests to the reduced terminal digest, and recomputed the ledger
   with the helper's generator. Pass one changed the ledger; pass two
   reproduced it byte for byte and fixed the point.
6. The helper's own closure validator then accepted the manifest and listed
   all three threads, and delivery published one terminal carrier at the exact
   head with the exclusive terminal label and zero unresolved threads.
7. Cost of the chained approach: several rejected submissions and several
   rebuilt state envelopes. Every rejection was pre-publication, so no retry
   risked a fork.

Convergence observation: the pass that confirms the fixed point usually
reproduces the previous ledger, so stop condition is byte equality of the
ledger, not equality of the digest string alone. Keep the non-derived inputs
frozen across passes; recomputing them inside the loop reintroduces the cycle.

## Terminal-introduced findings and anchor annex incident (2026-10-26)

A terminal GO delivery carried a case the earlier deliveries had not shown:
the terminal review itself raised new findings, and the visible content
carried an anchor annex. Identifiers are omitted under the privacy rules.

1. A findings round reached a complete GO state. During the terminal review,
   the reviewer recorded new nonblocking findings: two inline threads and one
   summary finding. These findings were raised in the terminal round itself;
   the exchange had no prior carrier history for them.
2. The new findings were kept out of the closure entries. The manifest placed
   the per-thread responses in the comments partition and the summary finding
   identity in the summary finding partition. The helper's anchor proofs
   verified the partition before delivery.
3. Two pre-publication rejections occurred during construction. The first
   manifest file was pretty-printed JSON. The second combined reviewer prose
   and anchor content with the deterministic ledger in the terminal visible
   content, without the annex marker structure; the helper rejected it with
   the visible-ledger mismatch, because its equality check compares the
   content up to the annex marker and unmarked extra bytes compare as ledger.
4. The rebuilt visible content placed the deterministic ledger first and the
   anchor annex as the final section after the annex marker line. The combined
   bytes — ledger, marker, annex — were hashed into the reduce event's
   visible-content digest; the envelope was re-reduced and re-rendered. The
   annex source was passed to the delivery helper with its anchor-source
   option. The helper splits the annex before the ledger-equality check but
   binds the annex bytes in the state digest, so the digest must cover both.
5. The canonical manifest was accepted. The helper published one terminal
   comment carrier at the exact head, generated the responses to the two new
   inline threads from the comments partition, resolved both threads, applied
   the exclusive terminal-state label, and reported zero pending threads. An
   independent forge readback confirmed the review identity, the two
   responded and resolved thread identities, the empty pending set, and the
   label set. The reviewed head did not move during delivery.
6. Cost of the two construction rejections: two rejected submissions and one
   rebuilt state envelope. Every rejection was pre-publication, and a forge
   readback confirmed nothing was published, so each retry was safe.

Partition observation: the anchor proofs are the helper's own check of the
terminal-introduced partition. When the proofs pass, the closure entries hold
only findings the exchange already tracked, and every terminal-round finding
has a comments or summary partition record. The partition check runs
pre-publication, so a partition error is an input repair, not a structural
rejection.

Annex placement observation: the annex is the final section. The helper splits
the visible content at the annex marker and compares only the ledger part for
equality, but the state digest binds the full bytes. Annex content before the
marker compares as ledger and fails; annex content omitted from the reduce
digest fails the render check. The delivery helper's anchor-source option
binds the same annex bytes at publication.

## Nonterminal no-go delivery — published-review identity form (2026-10-28)

1. A round-1 source review closed with a nonterminal no-go state: two
   findings, an exact-head binding, one linked requirement. The reviewer
   published one comment review carrier at the exact head, carrying an
   anchor annex after the deterministic annex marker. The same carrier
   acted as the delivery's proof review.
2. Two delivery submissions were withheld at pre-publication input
   validation before the accepted one. The defects they fixed between them:
   the proof review was bound by its decimal database review identifier,
   which the helper rejects — the published-review identity must be the
   GraphQL review node ID — and the annex source was not supplied although
   the proof review carried a published anchor annex. Neither withheld
   attempt published a carrier and neither changed a state label.
3. The accepted submission changed only those two inputs: the GraphQL
   review node ID for the proof review identity and the annex source for
   the published annex. The helper delivered the exclusive nonterminal
   state label and reported the published review identity. An independent
   forge readback confirmed the label set at the exact head. The delivery
   result showed the state label only after the accepted submission, which
   confirms the withheld attempts mutated nothing.
4. Cost: two withheld submissions, zero forge mutations. Every rejection
   was pre-publication, so each resubmission was safe. The exact parameter
   names and value forms for the review identity and the annex source are
   interface witnesses of this helper generation; confirm them against the
   installed helper's signature before relying on them.

## Reframe terminal delivery — annex blank-line separation (2026-10-31)

1. A round-1 source review closed with two open threads when the linked
   requirement's scope note changed the requirements digest. The reframe
   route applied: one authority record published as a standalone comment
   review at the current head, then one reframe event reduced to a complete
   GO state whose findings were the reframe round's own new findings.
2. The delivery inputs were rebuilt in the verified order, but four
   pre-publication rejections occurred in sequence before acceptance. A
   forge readback after each confirmed nothing was published, so every
   retry was safe. The rejection reasons: the reframe authority receipt
   named the proof review by the wrong identity form (known class); the
   annex was appended directly after the ledger with no empty line, and the
   helper's annex parser rejected it (new class); after the annex fix the
   manifest still carried the earlier prose assessment as visible content,
   so the ledger comparison failed (known class); one rebuild wrote the
   manifest pretty-printed, which the canonical-form check rejected (known
   class).
3. The byte rule that the new class fixes: one empty line separates the
   ledger from the annex marker line. The annex parser reads top-level
   Markdown lines, so a marker that continues the ledger's last line is
   unreadable, and the delivery validator's split targets the
   blank-line-separated marker. The reduce digest binds the combined bytes:
   ledger, separator, marker, annex.
4. The accepted path: recompute the deterministic ledger with the helper's
   generator from the reframe closure entries; the entries closed the
   round-1 threads and carried the prior state digest rather than the
   terminal digest, so the ledger was stable and no fixed-point iteration
   was needed; bind the combined digest into the reframe event, re-reduce,
   serialize the manifest canonically, and deliver. The helper published
   the terminal carrier at the exact head, applied the exclusive terminal
   label, resolved all five threads (two closed historical threads and
   three terminal-introduced threads from the comments partition), and
   reported zero pending threads. An independent forge readback confirmed
   the published ledger and its closure digest.

## Reframe closure entries — prior-exchange threads (2026-10-31)

1. The same reframe delivery closed two still-open threads that the prior
   round-1 exchange owned. The closure entries named the prior exchange as
   the finding exchange and carried the prior carrier head as the origin
   head; the finding state digest was the prior state envelope digest and
   the superseding digest was the terminal reframe state envelope digest.
2. Each entry kept the prior state's stored finding disposition. The
   prepare-mode template prefilled `required` for every entry, but the
   prior state stored one finding as `required` and one as `suggestion`;
   the suggestion entry kept `suggestion` and validated. Each entry set
   the reviewer disposition to `withdrawn`, used the single canonical
   reframe closure-evidence sentence derived from the superseded state
   digest, carried the reframe authority receipt, and left the author
   fields null.
3. The reframe round's three findings were terminal-introduced findings:
   all three were inline finding threads in the comments partition, and
   the summary finding partition was empty. The helper's anchor proofs
   verified the partition. None of the three entered the closure entries.
4. Because the closure entries carried the prior state digest rather than
   the terminal digest, the deterministic ledger was not self-referential.
   The generator produced one stable ledger, its SHA-256 went into the
   reframe event's visible-content digest together with the annex, and no
   fixed-point iteration was needed.

## Anchor base binding incident (2026-10-31)

A terminal GO delivery exposed a base-identity rule that the earlier annex
deliveries had not shown. Identifiers are omitted under the privacy rules.

1. A multi-finding review round reached a complete GO state. The terminal
   visible content carried an anchor annex, built from an anchor source that
   recorded the reviewed head and a base commit.
2. The base commit in the first anchor source was the git merge base of the
   reviewed head and the base branch. The review record had bound a different
   base: the base ref commit that the forge recorded for the pull request at
   bind time. The two commits differ whenever the base branch advances past
   the branch point after the exchange binds its record.
3. The delivery helper withheld the submission at pre-publication input
   validation: `The pending publication anchors have a different base.`
   A forge readback confirmed no carrier and no label mutation, so the
   rejection was input-validation class and the corrected retry was safe.
4. The repair was not a manifest-only edit. The annex bytes include the base
   anchor, and the reduce event's visible-content digest binds the full
   ledger-plus-annex bytes, so the corrected base moved the digest. The
   re-derivation was: rebuild the anchor source from the recorded base
   commit, rebuild the annex bytes, hash the combined bytes into the reduce
   event, re-reduce, re-render, and rebuild the canonical manifest. The
   accepted manifest carried non-ASCII text serialized as raw UTF-8 (default
   non-ASCII escaping disabled).
5. The corrected submission was accepted. The helper published one terminal
   carrier at the exact head, applied the exclusive terminal-state label,
   and an independent forge readback confirmed the label set and the head
   binding.
6. Cost: one withheld submission and one rebuilt state envelope. The merge
   base and the record base had been equal in the earlier annex deliveries,
   which is why this rule surfaced only here.

Binding observation: the review record's base is the identity the delivery
validates against, because it is what the exchange bound when the round
started. The merge base is a property of current ancestry and drifts as the
base branch advances. Anchor bytes that must match the record have to be
derived from the record, not recomputed from ancestry at delivery time.

## Historical carrier anchor mismatch — range state location (2026-11-01)

1. A round-2 review reached a terminal GO. The exchange carried one
   historical no-go carrier from round 1 at an older head, with two required
   findings anchored inline.
2. Terminal delivery stopped at preflight with `Publication anchor proof
   failed: The publication anchor manifest does not match immutable source.`
   The check that failed was the verified-state-chain replay of the round-1
   carrier, not the pending terminal manifest. Nothing was published, and the
   exchange label and threads stayed unchanged.
3. Root cause: the round-1 state envelope recorded each finding location as a
   line range, for example a path with a start line and an end line, while the
   published annex and the two inline threads bound one exact line inside that
   range. The reducer had produced the range locations, and the annex was
   computed from separate precise coordinates.
4. Isolation evidence: regenerating the annex from the state range locations
   returned `summary` with reason `non_source_location` for both findings,
   because the location parser accepts only `<path>:<positive-line>`.
   Regenerating from the precise annex coordinates reproduced the published
   annex byte for byte, including the base, head, merge base, and both
   diff-lens hunk digests. Only the location form differed.
5. No repair existed in the session. The published body is an immutable atomic
   carrier, so an edit fails the carrier parser checks. The historical
   compatibility proof is invalid when the same state already has an annex.
   No delivery option skips historical source verification, and patching the
   verifier would be a validation bypass.
6. The nonterminal label delivery had succeeded earlier on the same defective
   carrier because that path verifies one carrier proof and does not replay the
   full chain. A terminal GO replays every carrier, so a latent anchor defect
   surfaces only at the terminal round.
7. Prevention: give each anchorable finding one precise coordinate, and use
   that same string in the state location and in the anchor-manifest input.
   Keep ranges in prose fields such as evidence text, never in a finding
   location that must reproduce an inline anchor.

## Evidence limits

Nine live cases plus one withheld terminal delivery, one exchange tooling
generation each. The invariants (digest order, deterministic visible body,
canonical manifest form, rejection-class triage, structural carrier-history
rejection, fixed-point convergence, terminal-introduced partition, annex
placement, annex marker blank-line separation, annex base
binding, chain-scope anchor-source requirement, withheld
pre-publication rejection safety, anchor-location reproducibility,
prepare-then-fill order and thread flush, resume adoption, reframe closure
entries) follow from
the fail-closed validator design and do not rest on
frequency. Interface details (positional argument, mode flags, import context,
anchor-source option, published-review identity form) are generation-specific witnesses; confirm them against
the installed helper's signature before relying on them.

## Prepare-then-fill and thread flush (2026-10-31)

Sixth live delivery. A two-file change reached a clean zero-finding round-1
assessment at a rebased head. One old-head inline thread remained open. Its
finding was the aggregation-tail assertion, and the rebased head already
carried the corrected assertion.

Findings from this delivery:

1. Answering a fixed legacy thread fails unless the current exchange records
   that finding. The reducer returned a terminal-state rejection first. After a
   clean terminal round was reduced, the same answer was still impossible
   because no carrier owned the finding identity.
2. A direct thread resolution with a linked evidence comment let a clean
   terminal round deliver at the same head. The delivery result reported
   `status=delivered` with the exclusive terminal label, and the readback showed
   zero open threads.
3. The prepare-mode output was a template with a null state and empty visible
   content. Six deliver-mode submissions were withheld before publication: the
   requirement-issue flags, the null state, the bare state record, the empty
   visible content, a visible digest from a ledger built before the reduce, and
   a scope digest captured before a body-text correction. The corrected
   manifest was accepted on the seventh submission.
4. A pull-request body correction moves the live scope digest. The reduce binds
   one scope digest, so collect the scope again and bind the new value before
   delivery.
5. Required checks started only after the terminal label was applied. The two
   earlier failed jobs were label-precondition failures from a run before the
   label existed, and both had a passing re-run at the same head. Auto-merge
   with the squash method merged the pull request when the required checks
   passed.

## Resume around an existing terminal carrier (2026-10-08 incident)

Ninth live incident, observed during a review-campaign delivery attempt on a
pull request whose current head already carried a published terminal GO state
carrier from external automation. Two older-head terminal exchanges on the
same artifact met the completed-history conditions, so no new assessment was
made; delivery completion ran against the existing current-head carrier.

1. Pre-flight checks passed: the live scope digest and the
   linked-requirements digest equaled the carrier's bound values, the
   closure-manifest preparation returned an empty entry and comment set, and
   the published review body verified with extraction and full state replay.
2. The manifest `terminal_visible_content` was the exact visible section (the
   digest matched the carrier's bound visible-content digest). The manifest
   `state` used the normalized envelope that extraction returns; the
   published carrier held the original envelope. The two envelopes carry the
   same state digest and differ in one byte: the `schema_version` digit
   (original 1, normalized 2).
3. The delivery invocation returned an error after making one write. Review
   listing showed a new review submitted at the same second the process
   wrote its error output: a COMMENTED review at the same head whose body was
   byte-identical to the render of the manifest, 4219 bytes, equal in length
   to the published carrier and differing from it only at the
   `schema_version` digit. No thread or label mutation occurred.
4. The error was the duplicate-state rejection: "A reviewer round has
   duplicate reviewer state messages." The helper's adoption step renders the
   terminal body from the manifest and selects an existing review only on
   exact body equality; with the one-byte difference it saw no existing
   terminal record, posted the rendered body as a new review, and then failed
   its post-publication chain verification when the two reviews presented one
   state digest.
5. Every later delivery invocation failed in the pre-publication chain scan
   on the same duplicate digest, with zero further forge writes. Submitted
   review deletion is refused; the whole-history duplicate-state repair is a
   tombstone body edit that removes the duplicate carrier from the chain
   (owner authority; see the record-repair skill). In this case no repair ran
   in the session; the artifact later merged with the externally applied
   exclusive terminal label, and the duplicate records stayed as history.
6. Diagnosis was repeated without writes by importing the delivery helper and
   recording the colliding state digests at the raise point; the trace put
   the duplicate at the post-publication history verification for the first
   run and at the pre-publication history verification for the later run.

### Extraction discipline observed in the same campaign

- The strict carrier extraction accepts one review body. A document produced
  by writing several review bodies back-to-back into one file is rejected with
  the malformed-or-not-final fence error, because the parser reads one final
  carrier section. Run extraction on each review body separately with its
  exact bytes; do not pool a multi-review listing into one input.
- A published body from the forge API can carry one trailing line feed; the
  one-line-feed repair rule in the carrier-repair skill still applies.

## Terminal GO delivery — historical carrier annex requires the anchor source (2026-10-31)

A terminal GO delivery hit a rejection that named the immutable source although
the new carrier carried no annex. Identifiers are omitted under the privacy
rules.

1. A round-1 source review closed with a nonterminal no-go state. Its comment
   carrier carried an anchor annex after the annex marker, prepared from the
   immutable source at that round's head. The exchange then continued: the
   linked requirements changed, an authoritative reframe started a new
   exchange generation, the author answered the required finding at a new
   head, and the reviewer reduced a terminal GO state over that answer.
2. The terminal manifest was built per this entry. The terminal visible
   content was the deterministic ledger with no annex, so the first submission
   supplied no anchor source.
3. The helper rejected the submission at pre-publication with `Publication
   anchor proof failed: Publication anchor verification requires immutable
   source`. Nothing was published.
4. Root cause: the helper re-verifies the publication geometry of every
   carrier in the verified chain. The historical round-1 carrier's annex was
   in that chain, so the anchor proof needed an immutable source although the
   new carrier and the ledger carried no annex bytes.
5. The repair supplied the repository root as the anchor source. The root was
   a complete, non-shallow checkout whose object store held the annex's
   pinned base and head objects. The pinned head belonged to a pre-rebase
   lineage that the current branch no longer referenced, but the object store
   still held it. The helper recomputed the annex from the source and matched
   the published bytes exactly.
6. The resubmission changed only the anchor-source input. The helper accepted
   it, published one terminal comment carrier at the exact head, generated the
   closure replies, resolved every open thread, and applied the exclusive
   terminal-state label with a zero pending set. An independent readback
   confirmed the carrier, its ledger, and the label set.
7. Cost: one rejected submission, zero forge mutations on the rejection.

Chain-scope observation: the anchor-source requirement is a property of the
whole verified chain, not of the new carrier's own content. Scan the chain's
published carriers for the annex marker before delivery, and supply the source
when any carrier carries one. Combine this with the prematerialize rule when
a pinned object belongs to a rewritten lineage: the source must hold the
objects, and a fresh clone of the current branch may not.
