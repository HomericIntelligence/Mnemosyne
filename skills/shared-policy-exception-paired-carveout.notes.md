# shared-policy-exception-paired-carveout — supporting evidence

## Source case (generalized)

A user asked to change a delivery workflow so that the worktree it creates is removed after the pull
request is created. The workflow contract said cleanup was a separate operation that required
explicit user authority. The shared workflow policy document said "Do not treat ordinary delivery
as a cleanup request."

Locating the rule:

- The installed harness copy of the workflow skill was a plain file. The surrounding installed tree
  had no repository metadata and no sibling policy docs directory.
- The source repository checkout carried both `skills/<workflow>/SKILL.md` and the shared policy
  document under `docs/policies/`. A grep for the rule phrase across the installed tree and the
  source found both sentences.

The paired change in one PR:

- Workflow contract: replaced the "separate operation" paragraph with post-delivery removal gated
  on four checkable conditions — the invocation created the worktree; the pushed head matches the
  worktree commit and the PR URL is verified; the tree is clean; and all unique state is pushed.
  Preserved the guards: non-forced removal, no branch deletion, no discarded changes, no
  pre-existing or foreign worktrees, leave intact and report otherwise, and preserve on failure.
- Shared policy: added a conditional carve-out sentence — a workflow that declares post-delivery
  cleanup can remove its own invocation-created worktree after verified remote delivery, provided
  the worktree is clean and fully integrated — and kept the default sentence for other deliveries.
- Peer workflows with their own cleanup contracts were left unchanged.

After publication:

- The installed copy was synced from the source file with `cp`, and the new sentence was confirmed
  by grep.
- Both delivery worktrees whose PRs were verified open and whose pushed heads matched the worktree
  commits were removed without force; branches were kept.
- The change merged, and the carve-out sentence remained in the source policy at a later revision.

## Validation evidence

- The source repository's skill validator passed.
- Markdown lint passed.
- Ruff check and format check passed.
- The Python test suite produced 1037 passed and 6 failures in one worktree-recovery test module.
  The same 6 failures reproduced on the pristine default-branch checkout: the host has git 2.34.1,
  which rejects `git worktree list --porcelain -z` with "unknown switch `z`". Classified as a
  pre-existing environment failure, not a regression from the change.

## Privacy

Local paths, host names, repository names, issue numbers, and commit identifiers are omitted as
non-public environment details. The generalized form keeps the decision value: paired edit,
bounded conditions, explicit carve-out sentence, and source-then-installed deployment.
