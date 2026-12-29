# plan-proposal-vs-repo-contract — notes

Supporting evidence for [plan-proposal-vs-repo-contract.md](./plan-proposal-vs-repo-contract.md).
The repository, issue numbers, hostnames, and product names of the source session are withheld.

## Evidence type

- verified-local: the base-tree checks and contract citations ran on a fixed base commit; the
  canonical plan was prepared and published through the issue-plan review exchange. No
  implementation or test run is claimed.

## Observed pattern

An issue proposed a per-model command-line wrapper installer for a serving gateway. The
acceptance criteria were concrete: a working wrapper under a stripped environment, no token in
wrapper text, a flat owner-only key file with rotation, a liveness probe that refuses a cold
model, side-by-side models with a command-line override, and documentation. The "Proposed"
section added mechanism names:

- "Gateway default: `$NAME` env, else the standard endpoint constant." A base-tree search found
  no such environment variable. The sibling installers read a published gateway record from a
  file with an explicit override path, and the operations guide says the gateway URL changes on
  redeploy and clients must re-resolve it. A hard-coded endpoint constant contradicts that
  contract.
- "Key from a flat key file (mode 0600) or `$KEY` env." The repository's canonical credential
  chain is: environment key first, else a per-profile JSON credential store written by the CLI
  login flow. The acceptance criterion requires the flat file at a specific path and rotation by
  rewriting that one file.
- The repository has a sibling installer family for two other command-line agents: same shell
  structure, same gateway-record resolution with an override match-check, same credential
  resolution order, model catalog fetch with Bearer auth, atomic writes, and no secret in
  generated content. Contract tests live in a pytest module with a stub HTTP gateway, a
  sandboxed HOME, and fake binaries; there is no BATS suite in the repository.

## Decision effect

- The published plan kept every acceptance criterion and selected the established mechanism:
  gateway from the published record with the override match-check; key resolved with the
  canonical chain, then materialized to the criterion's flat file with mode 0600 and an atomic
  write; wrappers read only that flat file, because a POSIX shell wrapper should not require a
  JSON parser.
- The plan included a numbered "Decisions where this plan differs from the issue proposal text"
  section with `file:line` evidence for each substitution, and stated the operating consequence:
  re-run the idempotent installer after a gateway record change.

## Limits

- Planning evidence only. No implementation ran; the wrapper's behavior is a plan claim until the
  tests in the plan run.
- The issue's deployed-gateway observation (route present or absent in a live deployment) was not
  re-probed from the plan session. The plan cited the source registration and the issue's dated
  observation separately.
- Duplicate discovery compared the resolved corpus and the open pull requests visible at the
  session time; later merges can supersede the source case.

## Relation to other entries

- `planning-verify-issue-premise-before-implementing` covers proposal value choices that
  disagree with a live decision record, and Proposed-fix items that name absent files. This
  entry covers a live requirement whose proposed mechanism conflicts with the repository's
  established mechanism, and the plan record that keeps the reviewer informed.
- `plan-verification-commands-are-dry-run-before-approval` checks the plan's verification
  commands; this entry checks the plan's design provenance.
- `derive-pin-from-source-of-truth-not-hardcoded-literal` covers the general
  derive-don't-hardcode rule for build gates; this entry applies the same rule to an issue
  proposal during planning.
