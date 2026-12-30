# github-queued-checks-runner-backlog — supporting notes

## Source evidence

- Session: a recovery turn on 2026-12-18 after a cluster cutover outage and a
  model-availability stop. The recovery directive asked to re-read state, not
  repeat completed work, and report the next concrete result or the exact
  blocker.
- State read-back: the repository checkout was clean on the default branch;
  no session worktrees, background shells, or scheduler jobs remained. The
  previous turn's deliverable existed on the forge as an open pull request,
  so no delivery step was repeated.
- Pull request state: `OPEN`, `MERGEABLE`, `mergeStateStatus: BLOCKED`, head
  unchanged, 0 comments, 0 reviews. The check rollup had 17 entries, all
  `QUEUED` with empty conclusions. Three workflow runs (Required Checks,
  Validate Plugins, Release Linux x86-64) were queued from
  `2026-12-18T19:08:46Z`; one run's API record showed `run_started_at` equal
  to that time and no conclusion.
- Shared-queue evidence: `gh run list` for the same repository returned
  unrelated pull request runs created at `19:09:06Z` and `19:09:09Z`, both
  queued. The queue therefore covered more than this pull request.
- Resolution: the pull request merged at `2026-12-19T00:35:51Z` at the same
  head commit `eff63c69...`, about 5.5 hours after creation, with no branch
  change and no rerun.

## Verification evidence

- `gh run list --repo <owner>/<repo> --branch <branch> --limit 10 --json
  databaseId,name,status,conclusion,createdAt,event` returned three queued
  runs.
- `gh api repos/<owner>/<repo>/actions/runs/<run-id>` returned
  `{"status": "queued", "conclusion": null, "run_started_at": "2026-12-18T19:08:46Z", "head_sha": "..."}`.
- `gh pr view <PR> --json state,mergedAt,headRefOid` on 2026-12-30 returned
  `MERGED`, `mergedAt: 2026-12-19T00:35:51Z`, and the same head.
