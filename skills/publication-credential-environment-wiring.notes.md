# publication-credential-environment-wiring — Evidence Notes

Privacy-safe supporting evidence for the main skill. Project, organization,
branch, issue, host, and path identifiers are omitted.

## Source context

An independent read-only review examined a worker-owned stage runner at an exact
pull-request head. The runner had a repository-scoped publication environment
builder and a focused test for it. Source inspection showed that the builder was
called only for clone and for a detached review fetch. The implementation
publication path passed a separate signing environment to `git push`,
`git verify-commit`, and the forge CLI calls for pull-request listing and
creation.

The signing environment intentionally disables host and system Git
configuration and adds only the signing bridge. It contains no forge token keys
and no credential-helper configuration. The publication environment starts from
the remote-capable environment and injects an exact-repository credential
helper. The worker never gave that environment to the write path.

## Environment probe (key presence only)

The probe built both environments with dummy token values and printed only key
names and configuration presence:

```text
signing token keys:    []
publication token keys: [two token variables]
signing has GIT_CONFIG_COUNT: None
signing GIT_CONFIG_GLOBAL: /dev/null
```

No secret value was printed or stored.

## Test-gap observation

The focused credential-helper test called the helper directly and ran a real
credential fill against a controlled fake forge CLI. It did not exercise the
production push or pull-request call sites. The runner tests used fake Git and
forge boundaries that recorded arguments and ignored the environment mapping.
The helper test passed, but it did not show that any write operation received
the publication environment.

The CI result at the reviewed head was separate: the required lint job failed
because that focused test replaced `PATH` with a temporary directory plus the
standard fallback path, and the CI image did not have `git` on that fallback
path. This added a second environment-wiring defect: the test assumed its own
ambient executable layout instead of resolving the executable it exposed. That
failure is not the main rule here, but it reinforces the need to prove the
environment at the boundary.

## Review checklist

1. Enumerate clone, fetch, push, pull-request create/list, and direct API write
   call sites.
2. At each call site, record which environment builder supplies the mapping.
3. Build both environments in a probe and check token-key and helper-config
   presence without printing values.
4. Confirm that a write call site does not receive a signing-only environment.
5. Confirm that tests observe the environment mapping rather than only argv.
6. If a security claim says "repository-scoped credential", treat the claim as
   open until the write call sites are traced.

## Verification limits

- No live remote push, pull-request creation, or forge API write was executed.
  The authentication failure is inferred from the isolated environment
  configuration and the missing token/helper keys.
- The evidence is source inspection plus a local environment-construction probe.
  The review was read-only.
- The reviewed repository and head identifiers are withheld under the privacy
  rules.
- The local knowledge checkout could not refresh from the remote during this
  session. Duplicate discovery used the local revision and an open pull-request
  listing; the freshness limit is recorded in the delivery report.
