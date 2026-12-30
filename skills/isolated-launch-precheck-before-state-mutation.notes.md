# Notes: isolated-launch-precheck-before-state-mutation

Supporting evidence for the main skill. Generalized from a design review;
identifiers, paths, and credentials are omitted under the privacy rules.

## Verified context (privacy-generalized)

The reviewed path is an isolated qualification stack: a dedicated root tree,
a derived identity, a dedicated port set, a dedicated model set, and shared
services (a database, a metrics endpoint, a proxy). The caller prepares the
stack, issues a launch record, and then starts the services; a qualification
driver later asserts that the stack qualified.

## Evidence (review-derived, no execution)

- The isolation guard runs only inside the qualification driver, after
  credential files, shared-database rows, listener binds, and server starts.
- The preparation path issues a launch record that names the roots, ports,
  and hostname after writing credentials, with no isolation check.
- The canary's selected ports are checked against other fixed ports at
  preparation time, but not the blue-green offsets that the same port config
  would bind.

## Lesson

Guard placement, not guard content, is the failure mode. The prepare path
must validate before it writes anything, and the record issued by prepare
must not be treated as proof of isolation.

## Verification limit

The review and the source read were read-only and did not execute the stack,
the launch, or any shared service. The rule is review-derived. No command
output, measurement, or test run is claimed.
