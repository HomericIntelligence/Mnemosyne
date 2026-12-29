# Notes: parity-mirror-sibling-arm-residual

Privacy-safe supporting evidence. Source: one multi-round source review exchange on a shared forge (details generalized).

## Decision trace

- The round-2 blocking finding asked the author to mirror a two-way failure distinction from a second request path into a first request path, make one of the responses budget-exhaustible for the retry loop, and extend the selection tests to the emptied-pool outcome and a second routing arm. Its closure text named the mirror, the marker or predicate, the tests, and the documents.
- At the round-3 head, the first and second routing arms both called one shared helper. The helper returned the not-found response only when no member was registered, and returned the unavailable response plus the retry marker when members were registered but none was selectable. The retry predicate consumed the marker. The tests covered the emptied-pool outcome and the second arm, and the documents described the distinction.
- The third routing arm branched before the shared helper and returned the not-found response unconditionally. The same arm did so at the review base commit, and the correction diff did not touch that arm.
- Classification: the finding's clauses were delivered, so the finding was resolved. The third arm kept behavior unchanged from the base commit and was outside the closure clauses, so it became a new minor nonblocking finding with an anchor at the residual line and a base-parity proof. The round closed with a GO verdict and one nonblocking finding.

## Boundary observations (not part of the rule)

- The closure text can mention an arm-level residual in its background discussion without making it a closure clause. Check the literal clauses first, then classify the residual on its own evidence.
- A sibling arm that lives in the same handler as the corrected arms is easy to miss when the verification greps for the new helper name: the sibling arm never calls the helper. Enumerate the arm branches in the handler instead of grepping for helper call sites.

## Generalization limits

- The base-comparison rule needs the exact review base commit. If the base commit is not recorded in the exchange, reconstruct it from the review record rather than using the current default-branch tip; a tip comparison can turn base drift into a false regression.
- The nonblocking class applies only when the later-finding rules treat retained base behavior as nonblocking. Under a contract that requires every arm to mirror the distinction, the same residual would reopen the finding as blocking.
