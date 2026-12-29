# Notes: pr-review-bind-nonclosing-requirement-issue

Supporting evidence for the main skill. Generalized from one live review
exchange. Identifiers are omitted under the privacy rules.

## Source incident (2026-10-07)

1. The artifact was a two-file continuous-integration change: a test-profile
   workflow definition and its policy test. The pull request had a summary and a
   validation note, and no closing reference. The strict evidence collection
   therefore reported the closing-reference list empty and bound zero linked
   requirements with the empty-set digest.
2. The head branch name carried an issue number. The referenced issue was open.
   It held a requirement statement, the evidence that motivated the change, a
   reviewed plan with an independent plan-review GO, an acceptance section, and
   a boundary note that separates the work from a different issue. The plan
   named the mechanism, the shard count, the determinism and weight rules, the
   preservation constraints, and an explicit proof obligation across three shard
   counts.
3. The strict collection was re-run with one canonical issue URL as the
   requirement argument. The result bound one requirement: canonical URL,
   repository, number, title, body, state, and comment history in one content
   digest and one aggregate requirements digest.
4. The source review mapped each acceptance item to current-head evidence:
   complete and disjoint shard assignment from the runner implementation and its
   tests; preserved single-shard defaults; the preserved aggregate job
   dependency; and the preserved scoped-job no-op path. The item that required
   hosted wall-clock evidence became an issue-owned evidence limit, not a
   source-review finding. The issue stays open after merge by design, and the
   review added no closing keyword.
5. The source review raised one minor required finding: a sentence in the
   document that enumerates the sharded profiles was stale. The author fixed it
   in one signed commit. That commit added the documentation path to the
   changed-path set. The author response updated the scope set and supplied a
   scope-change reason. The reviewed-scope digest (pull-request metadata) and
   the requirements digest both stayed unchanged because neither the
   pull-request metadata nor the bound issue content changed.
6. The round-2 assessment resolved the finding and returned a terminal GO.
   Terminal delivery used manifest preparation with the same requirement flag,
   and the returned requirements binding named the canonical issue URL set.
   Delivery mode ran with no requirement flag and published the terminal carrier
   and the exclusive implementation-state label.

## Second source incident (2026-11-01)

1. An open review exchange had bound one non-closing requirement issue through
   an explicit requirement-issue flag during round 1. The retained state
   carried the aggregate requirements digest.
2. A new head commit repaired two required findings. The author-response
   transition revalidated the reviewed scope and requirements before reduction.
   The first collection run used default flags and bound zero linked
   requirements; its empty-set digest differed from the retained digest.
3. A second collection run repeated the original requirement-issue flag and
   reproduced the retained digest exactly. The equality proved that the bound
   issue content had not changed, so the author-response event kept the
   retained requirements digest.
4. The new head added paths to the changed set outside the round-1 scope. The
   author-response event carried the complete changed-path scope set and a
   scope-change reason. The event bound the current head, the current
   reviewed-scope digest, and the unchanged requirements digest.
5. The author-response event reduced to the awaiting-reviewer phase with the
   review round unchanged, and the published review carrier read back
   byte-exact.

## What the binding changed

- An unbound review would compare the diff only to the pull request summary.
  The summary carries implementation claims and no observable acceptance
  condition. The reviewed plan and its proof obligations were only in the issue.
- Binding the issue moved the requirements digest from the empty-set digest to
  the aggregate digest over the issue content. Rebinds and manifest preparation
  repeated the flag to keep that digest consistent.
- Binding did not add a closing keyword. The issue stayed open for the
  hosted-evidence obligation, so the review verdict remained a source-review
  verdict and did not claim the hosted criterion.

## Cross-references

- Requirement flags belong to manifest preparation, not delivery mode. See
  [review-exchange-terminal-manifest-construction](review-exchange-terminal-manifest-construction.md).
- The reviewed-scope digest binds pull-request metadata, not the file list, so a
  corrective commit that adds a path changes the scope set and the
  scope-change reason but not the reviewed-scope digest. See
  [review-exchange-head-refresh-carrier-repair](review-exchange-head-refresh-carrier-repair.md).
- Closing-keyword eligibility is a different decision: it asks whether the
  change proves the complete issue. See
  [gh-create-pr-linked](gh-create-pr-linked.md).
