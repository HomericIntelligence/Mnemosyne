# Supporting Evidence: Absent Artifact Fresh Branch Requires Input Binding

## Privacy Screen

This note contains no repository names, issue numbers, pull-request numbers,
personal identifiers, absolute paths, or credentials. It records only the
generic decision evidence and the verification limits.

## Source Evidence

- A review at one pull-request head found that an admission validator returned
  early when the current plan was not finalized. The validator therefore
  treated every non-finalized plan as a fresh admission.
- The changed-intake test for an ordinary plan failed at the review head and
  passed at the merge base. The admission carried a digest of the sealed plan,
  but a source edit replaced the body with ordinary idea text. The early return
  skipped the digest comparison and allowed the changed intake through.
- The repair made the non-finalized branch compare the admission digest with
  the expected input body. A fresh admission binds its digest to that input.
  Any other non-finalized state stops with a reconciliation hold.

## Secondary Decision Evidence

- The first strict repair required a finalized plan for every admission. It
  broke the legitimate fresh planning path: after a private plan was sealed and
  the admission digest was rebound to it, the source still had no finalized
  plan.
- The final repair records the produced private plan digest at the explicit
  rebind point. Later validation accepts that recorded digest and does not
  infer the produced state from a changed digest or from mutable source state.
- A new parametrized regression covers both a fresh admission bound to the
  input body and a changed intake on a sealed admission. The focused selection
  also covers the post-planning path and the original changed-intake case.

## Verification Evidence

- Changed-intake regression and fresh-versus-sealed regression: 3 passed.
- Focused source-entry, execution, and placement files: 73 passed.
- Lint, format check, and type check passed on the three changed source files.
- Since the repair, the branch commit was verified as signed and pushed with a
  lease bound to the prior head.

## Limits

- The focused verification did not run the full repository test suite.
- No live end-to-end environment was available for this repair. The evidence
  is limited to focused tests, static checks, and source inspection.
