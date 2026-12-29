# Notes: review-exchange nonblocking finding keeps GO

Privacy-safe supporting evidence. Repository names, issue numbers, comment identifiers, commit
identifiers, and local paths are withheld.

## Observed sequence (privacy-generalized)

A bounded plan-and-review batch agent ran the issue-plan review-exchange protocol on five issues.
Three of the issues reached a round-1 reviewer assessment with a sound plan and one small
non-required finding each:

- two findings were single `file:line` citations that drifted by a few lines between drafting and
  publication (reported by the reviewer as `severity: nit`, `disposition: nit`);
- one finding was an imprecise line range for the same reason.

For each assessment:

1. `prepare-review` received the reviewer assessment event with `coverage_complete: true`,
   `responses: []`, `new_findings` containing the one non-required finding, `stop_reason: null`,
   `legacy_import: false`, and `scope: []`.
2. The prepared result reported `status: ready`, `next_action: finalize`, and a state record with
   `phase: complete`, `verdict: GO`, `next_action: finalize`, and `round: 1`. The stored finding
   entry reported `state: nonblocking` with disposition `nit`.
3. The canonical review comment was published and the publication verifier returned `verified` with
   a receipt on a fresh snapshot. The exchange then awaited finalization.
4. No author-response round occurred for these exchanges; every recorded finding stayed in state
   `nonblocking`.

## Helper facts confirmed against the exchange interface

- A `critical`, `major`, or material-architecture finding must use `disposition: required` and a
  nonempty `closure_condition`. A `nit` or `FYI` severity must use its matching non-required
  disposition with a null `closure_condition`. A `minor` severity can use `required` or
  `suggestion`.
- Initial findings store state `open` when required and state `nonblocking` otherwise.
- Nonblocking findings keep their state and need no author response.
- A reviewer assessment with complete coverage and no active required finding reduces to
  `phase: complete`, `verdict: GO`, `next_action: finalize`.
- `scope: []` on a versioned plan selects the plan's declared target set; a nonempty list must equal
  those targets.

## Limits

- The observation covers three round-1 assessments on the issue surface; later-round non-required
  findings and pull-request-surface terminal manifests have separate rules and were not exercised.
- The finding dispositions were chosen by the author of the review event; the observation confirms
  the reducer outcome, not the review quality of the underlying plans.
