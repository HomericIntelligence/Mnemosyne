# Evidence Case

## What happened

A supervision lane updated a maintenance branch with a lease-bound replacement push. The expected
object identifier was the lane's own previous push, so the lease check passed. The remote branch
also held a commit from the authoring session, written minutes earlier on a separate topic.

The replacement removed that commit. The lane saw the missing commit, restored it as the base of
its own three commits, and reported the incident. The author's work returned to the branch, and the
pull request merged with it as the base.

## The two checks that decided the outcome

1. **Ancestry.** The foreign commit was an ancestor of the lane head, so the restoration was real
   and not a re-description of the same content.
2. **Content count.** The author's commit held 17 test functions in one test file. The merged head
   held 18. The single added test is the lane's own delta, so the restoration added nothing and
   removed nothing beyond that.

A tree comparison alone would not have decided either point: the lane rebuilt several files, and a
same-path change can hide a lost fix.

## Why the lease did not prevent it

The lane read the lease as "the remote is what I last pushed, so I may replace it". A lease binds an
object identifier, and the identifier was the lane's own commit. The foreign commit was written
between the lane's pushes and reached the remote after the lane read the identifier.

## Report wording that keeps the incident auditable

- Name the dropped commit identifier and its author.
- Name the restoration commit, and say which commit is its base.
- Give the ancestry result and the content check result.
- Say whether any author commit remained missing. Do not claim "nothing was lost" without both
  checks.
