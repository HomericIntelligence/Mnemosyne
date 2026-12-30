# Knowledge Freshness Before Procedure Execution — Notes

Privacy-safe supporting evidence for
[knowledge-freshness-before-procedure-execution.md](knowledge-freshness-before-procedure-execution.md).
No project, path, host, or model identifiers.

## Case evidence

- One operational session followed a documented retirement procedure for a
  production record removal. The procedure was retrieved in an earlier
  session context; the execution session did not re-check the copy.
- The freshness resolver timed out on its bounded fetch and reported
  "freshness could not be verified or updated". The copy was treated as
  current because no error stopped the work.
- A later comparison showed the managed knowledge checkout lagging the
  default branch by 109 commits, and a second development clone lagging by
  306. Two stale copies of the same corpus, different ages — a raw clone
  without the resolver is not a safe fallback.
- The upstream amendment merged before the session raised the procedure's
  version and added a prohibition on one manual action the older version
  permitted. The change was a rule change, not a wording change.
- The deviation was disclosed to the owner after discovery. The owner chose
  to keep the executed action; the related tooling gap was filed separately.
  The backup and the operation record name the currency state.

## Verification mechanics

- Resolver output shape: a JSON document with `freshness_limit`,
  `limitations`, `refresh_state`, `revision`, and `trust_basis`. A fetch
  timeout yields `refresh_state: "unavailable"` — that is an unknown, not a
  currency result.
- Currency comparison: `git rev-list --count HEAD..origin/<default>` gave the
  lag (109 in the observed case); `git diff HEAD..origin/<default> --
  skills/<entry>.md` gave the delta that mattered.
- Delivery-base pinning for the lesson's own pull request: the forge API
  commit SHA matched the local `origin/<default>` ref exactly, so the ambient
  ref was trustworthy for that read. Re-pin before each read in a multi-lane
  store.
- The resolver's write-mode refresh can refuse when the shared checkout
  carries a local commit that is not an ancestor of upstream. That refusal
  protects the shared checkout; it does not block delivery from the verified
  default-branch revision in an isolated worktree.

## Duplicate check at the delivery revision

- Name scan of 1384 main-skill entries at the delivery revision: no entry
  expresses "verify the currency of a guidance copy before following it".
- Closest entries inspected in full text:
  - an upstream-landing recheck entry — dedupes implementations when upstream
    lands the same scope; different object (a diff, not a procedure copy) and
    outcome (stand down, not follow-current).
  - a decision-premise revalidation entry — re-verifies a recorded decision's
    premises against live state; different object (world-state premises, not
    the guidance text). The new entry cross-references it as the companion
    check.
  - a skill-corpus maintenance entry — reconciles skills with current
    repository docs; maintenance direction, not pre-execution currency.
- 200 open pull requests scanned by name and changed paths: none targets this
  intent. Limit: the open-PR listing is capped at 200; entries beyond the cap
  were not enumerated.