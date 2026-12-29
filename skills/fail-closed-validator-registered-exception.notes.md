# Notes: fail-closed-validator-registered-exception

Supporting evidence for the main entry. All names, hosts, paths, record
identifiers, and counts are generalized.

## Source case shape

- A plan-and-review exchange covered a set of defect records from one deployment
  bring-up. One record described a deployed patch that narrowed a fail-closed
  engine-flag refusal to one pinned model artifact.
- The validator refused a specific engine flag for every model repository. The
  proposed exception was a single-entry set of exact triples: source repository,
  immutable revision, and sealed checkpoint content digest.
- The validator already held model-specific hard constraints beside the same
  rule, so the shared-code constant followed the file's own precedent.
- One existing parametrized test loaded every shipped rollout record, added the
  refused flag, and expected the refusal. That parametrization included the
  newly excepted artifact, so it pinned the removed behavior and would fail
  after the exception landed.
- The planned replacement covered two tests: an admission test that loads the
  shipped record and expects admission, and a three-case mutation test that
  changes one key component at a time and expects the unchanged refusal.

## Cross-record evidence verified during the exchange

- **Ordering:** the activating record edit adds the flag to the shipped record.
  Without the exception registry, the validator refuses that flag, so the record
  edit cannot pass validation or its tests. The exception registry must land
  first or earlier in the same stack.
- **Disputed identity:** a separate open root-cause record reported that the
  sealed checkpoint digest did not match the registered digest. The deployed
  release had edited the expected digest to match the live sealed artifact. The
  root-cause record states that a digest is derived from the staged files and
  that editing the expected value would hide the drift the check exists to
  catch. The relevant record for the exception binds the shipped record's
  current value and fails on drift until the root-cause record establishes the
  correct artifact. In the reviewed exchange, the exception's draft text quoted
  the deployed digest; the review recorded that the shipped record's value at
  the reviewed commit is authoritative for landing and that the admission test
  binds both sides.
- **Override merge and key scope:** the guard checked resolved per-cluster flags
  while the exception key read base-level fields. The merge function
  concatenated the base value list with the override list, so a base-level
  entry reached both resolved clusters. One key component (the revision) had a
  per-cluster override, while the source repository and digest had none. The
  review recorded the residual as non-blocking because the shipped record pinned
  both clusters to one revision. A future record could diverge the revision
  while the base triple admits.
- **Derived identity:** adding the flag changed two content-derived identities
  (fast-start deployment identity and donor compatibility identity) pinned in
  tests, because those derivations bind engine arguments. The plan recomputed
  and updated both pinned digests in the same change.
- **Inline trail:** the deployed comment on the activating flag cited an
  unrelated issue record. The plan corrected the reference to the record that
  owns the exception registry while keeping the rationale text.

## Evidence limits

- The exchange produced plans and reviews only. No implementation, branch, test
  run, or CI run followed the planning exchange in this source case.
- Code, configuration records, and test citations were verified against the
  repository at a stated commit during planning; the repository advanced
  between the deployment bring-up and the planning session, so a few of the
  must-not-land edits were already delivered and were triaged out.
- The override-merge concatenation observation is specific to the inspected
  merge function. Re-read the merge function in a new codebase before you claim
  base-level coverage.
- The mutation-test pattern (one component changed per case) was planned and
  reviewed, not executed.
