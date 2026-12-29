# Notes: issue-review-premise-false-closeout

Supporting detail for the main skill. Not loaded during retrieval.

- Session source: one independent round-1 review of an issue plan whose disposition was a verified
  closeout in a Python service repository; project, repository, paths, and identifiers are withheld.
- Base check: the base commit equaled the default-branch tip and was an ancestor of it
  (`git merge-base --is-ancestor` returned true).
- Never-on-default check: `git log --all -S <token> -- <path>` returned exactly one commit for each
  of the two premise tokens. `git branch -a --contains <sha>` named one preservation branch.
  `git merge-base --is-ancestor <sha> origin/main` returned false. The branch pull request was open
  with "do not merge" in its title.
- Deployed-release check: `git show <release-sha>:<path>` had zero matches for both tokens.
- Base-file check: `git show <base>:<path>` had zero matches for both tokens. The cited function
  matched the cited range exactly; the validator call raised before the removal call; the
  generation guard returned before the removal; the absent-record path returned false; the host
  field was a property derived from a URL field.
- Coverage gap: `git grep` over the test tree at the base for the validator symbol and the error
  text returned no match. A nearby preservation test called a different, locked withdrawal
  function.
- Test re-execution: detached worktree at the base; private temporary directory mode 0700;
  `umask 022`; four exact node identifiers collected six cases (one node was parametrized three
  ways); six passed; worktree removed after the run.
- Hosted evidence: the cited CI run was success at the base head. The latest scheduled nightly run,
  confirmed by listing the workflow's runs, was a failure on an older head; failed jobs were
  unrelated PostgreSQL shards and a nightly aggregate job.
- Verdict: GO round 1, coverage complete, zero required findings. The review comment was published
  through the canonical exchange and the readback verified.
