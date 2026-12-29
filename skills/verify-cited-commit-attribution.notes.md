# Notes: verify-cited-commit-attribution

Supporting evidence for the main entry. All names, paths, identifiers, dates, and counts are
generalized.

## Source case shape

- An independent issue-plan review verified a plan whose verified-facts section named the commit
  that removed several entries from a deployment-policy configuration file.
- The plan said a production promotion commit merged shortly before the incident performed the
  removal. The cited commit resolved, the date fit the incident timeline, and the configuration
  file at the review base contained only the surviving entry. Every end-state check passed.
- The named commit's own diff to the policy file added one unrelated trust-configuration field
  (eight inserted lines). It made no entry removal.
- `git log --follow --oneline -- <policy-path>` showed the removal in an earlier commit about two
  weeks before the promotion. The promotion commit delivered the state that the earlier commit
  authored.

## Why the wrong citation survived until review

- Promotion commit metadata (title, date, and PR number) matched the incident story: the incident
  was reported the day after the promotion merged. The promotion was the visible event, and the
  end state agreed.
- The plan inferred authorship from the state change and the timeline. It did not read the cited
  commit's diff for the policy path.
- The reviewer read the diff of the cited commit for the named path, found only the unrelated
  field, then matched the removal with `git log --follow` on the path.

## Classification in the review

- The load-bearing claim (production permits only the surviving entry at the base) was true at the
  base commit.
- The plan's selected change did not depend on the attribution. The review filed one minor,
  non-blocking finding with the actual authoring commit as evidence, and asked to correct the
  evidence sentence or keep the documentation wording in production-rollout terms ("since the
  promotion" remains accurate).
- The verdict did not change. A wrong citation that changes the wording of a durable record earns
  a correction; a wrong citation in a non-load-bearing evidence sentence is a disclosed blemish.

## Verification limits

- Observed once. The decision branch generalizes to any promotion, release, deployment, or
  merge-snapshot commit that delivers state authored earlier: VCS history names the authoring
  change, and the release or deployment record names when the state reached the running system.
- Squash merges and generated snapshots can combine several authoring commits. `git log --follow`
  and `git log -S` on the exact path or value remain the recovery path.
- File history can cross a rename. `--follow` keeps a rename from hiding the authoring commit.
