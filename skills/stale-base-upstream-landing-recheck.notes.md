# Notes: stale-base-upstream-landing-recheck

Supporting detail for the v1.1.0 amendment (resume after a long pause).

## Source case (generalized)

- A multi-phase implementation started from an approved plan on a branch cut
  from the default branch.
- The session stopped during an infrastructure outage and resumed several
  weeks later.
- Fresh forge reads at resume showed:
  - the issue record was `CLOSED`, with a merged closing pull request and
    earlier pull requests in the same series;
  - a successor issue that extended the scope was also `CLOSED`;
  - the guard script and its wrapper test module already existed on the
    fetched default branch;
  - the local branch had no remote ref and no pull request;
  - `git rev-list --count <base>..origin/<default>` reported 1798 commits.
- The local branch held two committed phases plus partial uncommitted work
  for the next phase. The resume check ended the lane before any push. The
  worktree was preserved, and the caller received an external-state blocker.

## Commands that decided the case

```bash
gh issue view <issue> --json state,closedAt,closedByPullRequestsReferences
git ls-tree origin/<default> -- <guard-script> <wrapper-test>
git ls-remote origin refs/heads/<branch>        # empty output
gh pr list --head <branch> --json number,state  # empty list
git rev-list --count <lane-base>..origin/<default>
```

## Verification limits recorded at delivery

- The local knowledge checkout had a readable `HEAD`, but its revision was
  not an ancestor of the upstream revision. The checkout helper reported
  `freshness could not be verified or updated` in read-only and write modes.
- The default-branch head was read from the remote and used as the worktree
  start point. Open pull-request discovery used the forge API and reported
  no open pull request that changed the target entry.
- The local branch's guard check passed on the old tree before the resume
  check. This is not evidence that upstream work was absent.
