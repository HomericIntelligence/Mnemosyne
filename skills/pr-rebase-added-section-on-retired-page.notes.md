# Notes: pr-rebase-added-section-on-retired-page

Supporting evidence and provenance for
[pr-rebase-added-section-on-retired-page](pr-rebase-added-section-on-retired-page.md).
This file is outside normal retrieval.

## Source evidence

Session: a pull-request drive task with rebase-only authority on a feature branch that
added a new core module, its tests, a layer-registry row, and a layout docstring entry.
The same commit added one prose section to an architecture page.

During the rebase, trunk had deleted the architecture page set in a documentation
closeout that absorbed content into component pages. Git reported the conflicted path
as deleted in HEAD and modified in the replayed commit (`DU`). The rebase stopped with
a modify/delete conflict.

## Resolution record

- Trunk side: the closeout deleted the page and stated its absorber set.
- Branch side: one added section titled for runtime write authority.
- Decision: keep the deletion (`git rm <path>`), continue the rebase, report the
  dropped section as a scope delta, and name the re-review as the owner.
- Rejected relocation: the absorber pages use a template with fixed sections, prose
  denies repository paths and code file names, and a catalog allowlist entry exists
  per allowed span. Any of those four is a docs change outside the reviewed scope.

## PR-owned page host (v1.1.0)

Session: a pull-request drive task with rebase-only authority on a pull request that
had a delivered approval label at its old head. Trunk had deleted the operations page
in a documentation closeout that absorbed only caller-registered sections into
component pages. The pull request had added two prose blocks to the retired page in
two replayed commits, so the rebase stopped on a modify/delete for each.

No surviving component page stated the topic, and the component template denies
repository paths and commands in module-level prose. The same pull request had already
added a dated record page for the same issue, and that page carried one of the two
rules in a section. The dropped prose moved to that page: one rule merged into the
existing section and the other became a new section. A short relocation note recorded
the old page, the new page, and the reason. A link in the record page that named the
retired page was repointed. Both pages were registered in the documentation navigation
because a structural test requires every page in the navigation tree exactly once; that
test already failed at the original head for the record page.

The first navigation entry did not register: the unquoted YAML label contained a `#`,
so the parser treated the rest of the scalar as a comment. Removing the `#` from the
label fixed the parse.

The reviewed code and tests stayed byte-identical: the added lines of each code file
were compared by hash against the original head diff. The old approval label did not
cover the new head, and the delivery comment stated that.

## Contrast with `pr-rebase-conflict-resolution-patterns`

That canonical entry covers modify/delete in general ("verify stale base before
deletion"), which assumes the branch should probably delete. The branch that *added*
content to the deleted page has the opposite default, so the decision rule differs:

| Case | Branch side | Default |
| --- | --- | --- |
| Branch deletes, trunk edits | deletion | keep deletion after confirming the edit is stale |
| Branch adds, trunk deletes | addition | keep deletion, report the dropped content |

A related open change added the "union of both guards" branch to that entry. That
branch is about a resolution that keeps both sides of a competing design. This entry is
about content with no valid host after a retirement. Different decision, different
default, so they stay separate.

## Generalization limits

- The rule assumes the deleting change is newer information architecture. If the
  deletion was accidental or reverted, restore the page and re-apply the section.
- The rule assumes relocation changes decisions outside the review. If the delivery
  authorization already names the target page and its shape, relocate instead.
- A page that the same pull request already adds is a valid host for the dropped prose:
  it stays inside the reviewed file set and needs no new page ownership, template, or
  catalog-allowlist decision. Mark the move as a documentation scope change for the
  re-review.
- A documentation drop is a scope delta, not a blocking conflict, unless the reviewed
  behavior depends on the prose, for example a security contract stated only there.
