# Prepared Cut Not Run for a Failed Candidate — Supporting Notes

These notes record the privacy-safe evidence behind the main skill. They add no rules.

## Observation

A production serving platform ran a published release on one lane. A newer candidate sat on the
promotion branch, recorded in a prepared release run with a named version, a source commit, a prior
release, and an ordered step list. The live lane served the published release while the promotion
branch carried the candidate.

- The candidate was a frozen merge commit — not the current default branch tip. The checks that
  passed on the default branch described the default branch, not the frozen candidate.
- The promotion checks for the candidate failed across the shard set. A blocker comment on the
  promotion pull request recorded the failures and tied them to repairs that landed after the
  candidate was frozen.
- The candidate needed a fresh promotion branch from the current default branch before its checks
  could pass.
- A second serving lane had already advanced to the published-carrying candidate through a separate
  path. The record was per-lane; the second lane's publication did not change the first lane's
  state.
- A user directive said to "promote prod as vX". The live lane already served published vX. A cut
  of vX would not change the live state; the candidate that the directive pointed at was the one
  with the failed checks.
- The decision recorded: keep the live lane at the published release; report the divergence; do
  not start the prepared cut; leave the fresh re-plan to the owner.

## Interpretation

A prepared run is a plan. The plan's step list, the candidate's commit, and the deployment branch tip
looked releasable, which is why the failure shape is misleading. The actual verdict came from three
facts: the candidate is frozen, the checks failed at that commit, and the directive named a version
that the live lane already served. The blocker is recorded on the promotion artifact so the owner
sees the reason. The cut is not resumed, not started, and not retagged.

## Limits

- The source session observed the failure through the promotion pull request's blocker comment and
  the prepared run record. It did not run the cut, so the failure shape is reported from evidence,
  not from a live run.
- The per-lane observation involved two lanes; the rule generalizes to any lane count.
