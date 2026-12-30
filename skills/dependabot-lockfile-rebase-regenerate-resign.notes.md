# Notes: dependabot-lockfile-rebase-regenerate-resign

Supporting evidence for v1.2.0 (the `stale info` compare-and-discard branch)
and v1.3.0 (the history-preserving merge branch). Details are generalized;
names, identifiers, and repository-specific values from the source sessions
are withheld.

## Source session (v1.2.0 evidence)

- Context: one batch rebase of five open pull requests onto a moved trunk in
  a repository with label-gated CI. One PR was a dependency-bot branch for a
  Python dependency group; another bot branch for a container image group
  needed no rebase at all.
- The bot branches were fetched at batch start. The Python-dependency branch
  rebased cleanly onto the new trunk tip and every rewritten commit verified
  with a local signature.
- The lease push of the rebased bot branch failed with `stale info`: the
  remote ref had moved since the fetch.
- Re-fetch showed the bot had force-updated its own branch during the batch.
  Its new head sat directly on the current trunk tip (parent equal to the
  trunk head), with a regenerated bump whose subject differed slightly from
  the local rebase ("across 1 directory" wording). The content differed from
  the local rebase only in the manifest and generated lock.
- Decision: the bot's regenerated head was newer evidence of the same intent
  and already based on the correct trunk, so the local rebase was discarded
  (`git reset --hard` to the remote head) and nothing was pushed. The PR
  stayed mergeable; the only remaining gate was the repository's
  implementation label, which workers must not touch.
- Signature state: the untouched bot head showed `%G?` `E` locally (the local
  trust ring cannot check the bot's signature). The forge accepted it. No
  re-sign was needed or performed for that branch.
- Related observation from the same batch: an automation-authored branch
  carried stale conflict markers from an earlier rewrite in two of its
  intermediate commits; the marker named a commit that no longer existed.
  The final commit of that branch removed the markers, so the pull-request
  diff against the trunk was clean. Scan a rewritten branch's own commits
  for markers before treating intermediate-commit content as intended.

## Source session (v1.3.0 evidence)

- Context: a bounded integration of two open dependency-bot pull requests.
  Both pull requests were mergeable but their branches did not contain a
  newer default-branch policy fix or a required canonical transitive security
  pin. The task prohibited rebase, force-push, pull-request merge, and review.
- Each pull request received a separate isolated worktree at its exact live
  head. A signed DCO merge commit merged the freshly verified default-branch
  commit into each branch. The original bot head stayed as the first parent
  and the default-branch commit stayed as the second parent.
- One pull request changed only workflow action pins. The other changed only
  a generated lockfile. The clean merge retained the required canonical
  transitive dependency entry and hashes from the default branch. The final
  lockfile version set contained only the bot's intended dependency updates,
  the bot's transitive resolution, and the canonical entry from the merged
  base.
- Pre-publication validation ran the repository's canonical locked
  environment sync, read-only lock check, fail-closed dependency audit,
  offline workflow security scan, workflow schema validation, workflow
  inventory check, focused workflow and policy tests, and for the toolchain
  update also lint, format, and type checks. All passed. The dependency audit
  reported only its two expected local packages as not auditable.
- Both merge commits had valid local signatures, valid hosted signatures, and
  the required sign-off trailer. Each branch passed a normal fast-forward
  push after the remote head and pull-request state were checked. Both
  pull requests stayed open for independent review.
- The default branch advanced after both merges and pushes. The integration
  reported the exact base each branch merged and did not add extra merges to
  chase the newer default-branch commits.

## Verification

- The compare-and-discard decision ran against live remote state: the
  re-fetch reported a forced update of the bot branch, and the parent of the
  bot's new head equaled the trunk tip. Evidence observed directly in the
  session; no reproduction harness exists.
- Classification: `verified-local`. The merged entry's `verified-ci` instance
  (the constraint-edit and regenerate workflow) is unchanged by this
  amendment.
- The history-preserving integration ran against live pull-request and remote
  state. Local lock, audit, workflow, and focused tests passed, and hosted
  signatures verified. Hosted required checks were still in progress at the
  final reporting snapshot, so this branch is classified as `verified-local`
  and not `verified-ci`.
