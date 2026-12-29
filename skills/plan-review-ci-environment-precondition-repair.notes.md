# Notes: plan-review-ci-environment-precondition-repair

Privacy-safe supporting detail for
[the main skill](plan-review-ci-environment-precondition-repair.md).

## Session evidence (round-1 plan review)

- Context: independent plan review of a repair that provisions a system administrator group in
  two workflow files for a set of lifecycle tests. No production or test code changed.
- Hosted artifacts: downloaded the test JUnit artifact for six nightly runs across a 17-day
  failure window (first, middle, last, and three interior samples). Every sample failed the same
  eleven exact node IDs with the same loader error; one out-of-scope sibling case failed with the
  same error; two non-allocation cases passed in every sample. All sixteen scheduled runs in the
  window concluded failure.
- Duration observation: the first five samples failed each case in 0.3 to 0.6 seconds; the last
  sample failed each case in 7.8 to 8.05 seconds, and its passing cases also slowed to 3.2 to 7.9
  seconds. The plan's window-wide "about eight seconds" claim was accurate only from the head run
  onward. Disposition: nit, because the failure signature, node set, and repair did not depend on
  duration.
- Root-cause commit: `git log -S` on the loader error text and on the rendered flag both resolved
  to one commit, an ancestor of the review base. The cited line number matched neither the
  introducing commit (about 55 lines earlier) nor the review base (about 3 lines earlier).
  Disposition: nit, because file, symbol, error text, and unconditional behavior were present.
- Manifest history: the manifest at the review base and every historical version in all refs
  contained none of the eleven node IDs. An authority correction comment on the issue stated that
  the group was excluded after the related fixture repair merged, and the temporary-exception
  issue recorded the same exclusion. The plan's verified-absence plus conditional-removal step was
  accepted.
- Workflow policy: the workflow-structure test module ran in the pull-request tier. Only one job
  (a rootless validation job) had an exact step-identity list assertion and positional step
  indexes, and that job also banned privileged commands. The target test jobs used name-based step
  lookups, already used a privileged package install in the same job, and had a same-image
  `sudo groupadd` precedent in a sibling workflow.
- Harness identity: the test helpers defaulted the expected service GID to `os.getegid()`; the
  loader compared the provisioned group ID with that value. A group bound to the job user's
  effective GID therefore satisfies the check.
- Hosted proof staging: the failing profile triggered only on the default-branch schedule, and
  the promotion profile only at default-branch-to-production boundaries. The plan used a
  container RED-to-GREEN proof for the exact node IDs before merge and a post-merge artifact check
  for collected/ran/passed; an operator-controlled container workflow that also runs the promotion
  profile stayed out of scope.
- Review outcome: round-1 GO with two nit findings; coverage complete. Pre-publication identity
  check used two canonical snapshots with an identical prepared operation before publication, and
  publication readback was verified.

## Limits

- Artifacts from six of sixteen runs were sampled; all sixteen run conclusions were checked.
- The review was read-only; no local test run was performed.
- Workflow-policy assertions were read at the review base only.
