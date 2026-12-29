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

# Empty expected value (second case)

## What happened

A worker rebased a branch after its pull request had merged. The host deletes the source branch on
merge, so the check that read the remote head returned an empty string. The worker still ran a push
with `--force-with-lease=refs/heads/<branch>:` and the empty expected value. Git read the empty
value as "the ref must not exist". The ref did not exist, so the push passed and created the branch
again. The worker saw the new branch, deleted it with a lease pinned to the commit that it had
pushed, and removed its local worktree. No other author's work was affected.

## Reproduction (local, no network)

1. Create a bare remote and a clone. Push a branch, then delete the branch on the remote.
2. `exp=$(git ls-remote origin refs/heads/feat | cut -f1)` gives an empty string.
3. Add a commit and run `git push --force-with-lease=refs/heads/feat:$exp origin HEAD:refs/heads/feat`.
4. Git prints `[new branch]` and the remote branch exists again.

## Report wording

- Say that the expected value was empty and that the branch was re-created.
- Say how the stray branch was removed and with which lease.

# Shared author identity (third case)

## What happened

A signed commit on a shared branch waited for hosted checks when the remote head changed to a
different commit. The new commit had the same author identity as the branch commit, a different
committer identity, no signature (`%G?` `N`), and a failed forge commit-provenance check with
reason `invalid_signature`. A two-endpoint diff from the earlier branch head showed many unrelated
paths. The merge base against the target and `git show --stat <head>` showed the real patch: the
same single-file deletion, rebuilt on an older base while the target had advanced. The target had
also already absorbed another part of the original task.

## Decision support

| Question | Evidence |
| --- | --- |
| Is the commit mine because the author matches? | No: the committer differs and the signature is absent. |
| Did the unexpected head change the scope? | No: the endpoint diff included the target advance in reverse; the commit's own patch was one deletion. |
| Can the unsigned object stay on the branch? | No: the provenance gate requires a valid signature on each commit. |
| How was preservation proven? | By content: a new signed commit on the current base re-applied the deletion and removed a reference to the deleted path that the newer target had added. No unique foreign content was lost. |

## Report wording

- Name the committer and the signature state that marked the commit as foreign.
- Name the rebuilt signed commit and the base it sits on.
- Say that the re-sign replaced the foreign object by design, and give the content check that
  proves the foreign change survives.
