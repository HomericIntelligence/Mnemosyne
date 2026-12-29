# Notes: derived-name-format-change-census

Supporting evidence for the main entry. One planning session, one repository, pinned base
revision, no implementation.

## Session shape

- An author plan proposed a per-submission discriminator for a derived scheduler job name so that
  each replica job has one unique name.
- Review round 1 returned NO-GO with two major required findings and one nit:
  - the plan missed two durable-record model validators that compare the stored name with the
    legacy literal;
  - the plan missed a sibling qualification workflow that shares the submission path but lists and
    cancels jobs by exact legacy alias names through an injected queue view;
  - three file line pins drifted by one to two lines.
- Author round 2 re-read the base revision, widened the census, changed the plan, and the reviewer
  returned a terminal GO. The issue exchange then stopped for finalization.

## Census result at the pinned base

- One derivation function for the name.
- Six literal rebuild or matcher sites across three other modules:
  - two durable-record model validators (registration record, submission-claim record);
  - two sibling-workflow discovery sites (an exact-name set helper and a literal live-worker name
    comparison);
  - two scheduler query helpers (a namespace name enumerator and a qualification query with an
    exact-name server filter).
- The round-1 plan missed four of the six sites because they rebuild the spelling without the
  derivation function. A symbol search for the derivation function found only its callers.

## Extra surface found during the author response

The review finding named the registration-record validator. The re-verification sweep found the
submission-claim record validator too. It checks the same legacy literal and fires earlier, at
submission-claim time, before registration. Both validators now use the coexistence predicate for
the replica-kind arm; the donor-kind arm stays exact because the donor name remains
single-instance.

## Decisions recorded in the plan

- Discriminator: a random per-submission token of fixed length and charset. Rejected: a durable
  slot-index allocator (new state owner and claim protocol without a current consumer); an
  item-id-derived token (the name is rendered before submission returns the id).
- Durable name source: the verified name is already stored in the record fingerprint, so lifecycle
  checks read it and no record-schema change is needed.
- Sibling workflow: extend the canonical family predicate through its discovery path. Rejected: a
  legacy-name carve-out by run mode. A carve-out mints by mode, needs a mode flag through
  submission and rendering, and leaves the uniqueness requirement unmet in that workflow.
- Exact-name admission: a bounded full listing plus client-side family filter, keeping the refusal
  for names outside every admitted family.
- Rollback: the previous release's exact-name allowlist and record validators reject the new form,
  so a control rollback drains live new-form items first.

## Verification limit

Plan-stage only. No implementation, no commit, and no test run confirm the rule. The evidence is
code inspection at a pinned base revision and a two-round plan review exchange (NO-GO then GO).

## Boundary

This entry covers a format evolution of a derived name with legacy coexistence. It is not a full
logical rename (see `logical-model-family-rename-with-storage-exceptions.md`) and not an entry
removal sweep (see `config-entry-removal-repo-wide-identifier-sweep.md`).
