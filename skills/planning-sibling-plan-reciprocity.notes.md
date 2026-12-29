# Supporting evidence: planning-sibling-plan-reciprocity

Privacy-safe session details for [planning-sibling-plan-reciprocity.md](planning-sibling-plan-reciprocity.md). Internal names, paths, and issue identifiers are generalized.

## Source context

- Session class: issue-plan authoring in a multi-session documentation wave. The new plan covered one sub-component page; two sibling sub-component issues already carried reviewer-approved plans with published plan comments and plan-approval labels.
- Verification level: verified-local. Evidence commands ran against one base commit of the work repository and against the local knowledge checkout at the recorded revision.

## Observed facts

1. **Reciprocal boundary rows.** Both approved sibling plans excluded the new subject's scope from their own tables and named the new sub-component issue as the owner of that scope (for example: membership policy semantics and membership authority; membership policy and member/administrator control). The new plan's boundary table named the sibling owners and stated the split for the shared generation mechanism: the new page owns the generation lifecycle semantics and policy content; the registry sibling owns the recorded generation transitions.

2. **Conflicting owner reference.** One sibling plan named a sub-component page as the owner of an outer concern; the other sibling plan named the parent component index. Live issue titles showed the sub-component tier and the component tier. The new plan selected the sub-component reference that matched its own tier and the approved sibling at the same tier, and recorded the divergence.

3. **Inaccurate file-history attribution.** One approved sibling plan stated that the canonical template path was absent because a named merged PR removed it. `git log --all --oneline -- <template-path>` returned no output (the path never existed in history). `git log --all --oneline -- <structural-test-path>` and the named PR's changed-file list showed that the PR removed only the structural test path. A second sibling plan recorded the correct history. The new plan corrected the attribution using the observed results.

4. **Lesson version citations.** The sibling plans cited knowledge-base lesson versions (for example v1.2.0 and v1.1.0) that did not match the versions in the local knowledge checkout read during the session (v1.1.0 and v1.0.0 in the historical corpus layout, checkout revision recorded in the session). The new plan recorded the checkout revision and the observed frontmatter versions.

5. **Sibling state claims.** Each sibling plan stated that the other siblings had no published plan at its plan time. Direct `gh issue view` reads showed both siblings carried plan-approval labels and published plan comments, and that the adjacent issue and parent index had no plan comment yet.

6. **Misattributed boundary row.** A second authoring session in a similar wave attributed one excluded boundary assignment to two approved sibling plans in its evidence bullet after the row was read in one. A per-comment phrase lookup found the row in one sibling plan comment only; the second sibling plan's boundary named different concerns. The review recorded a minor nonblocking finding; a terminal approval sealed the plan, so the correction stayed in the review record. The plan scope, boundary table, and subject assignment were unchanged.

## Verification commands (generalized)

```bash
git log --all --oneline -- <path>                 # empty output = path absent from all history
git log --all --oneline -- <other-path> | head -1 # last change to the sibling artifact
gh pr view <pr> --json files --jq '.files[].path' # changed-file list of the named PR
gh issue view <n> --json state,labels,title       # live state, label, and tier
gh api repos/<owner>/<repo>/issues/comments/<plan-comment-id> --jq .body \
  | grep -io '<row phrase>'                       # per named comment: confirm the attributed item
grep -m1 '^version:' <knowledge-checkout>/skills/<lesson>.md
git -C <knowledge-checkout> rev-parse HEAD
```

## Outcome

The new canonical plan was prepared with the helper tooling, published once as an actor-owned comment, and verified by exact readback. Its boundary table and evidence base carried the re-derived facts and the sibling owner references. No sibling plan was edited.
