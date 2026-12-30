# Notes: host-bound-admin-cli-overlap-step-release-tree

## Composite admin driver and service-owner local inputs (2026-12-19)

- An administrator account had a valid personal administrator credential.
  Typed read requests through the operator route exited 0.
- The local release cutover driver read service-owned records directly from
  the shared deployment root: the release manifest (0600), active operator
  heartbeat (0600), runtime state and gateway logs in 0700 directories, and
  the service key file (0600). The administrator account was in the service
  group, but those modes give the group no access.
- Without the heartbeat, the driver's local preflight classified the live
  operator as dead and would refuse the cutover. This was a local access
  boundary, not an outage or an authentication failure.
- The supported split: the service account runs the full cutover driver in
  the service-owned allocation; the administrator account approves the
  promotion and uses typed admin requests and readback. The promotion itself
  is a forge workflow (controlled candidate ref and reviewed merge), not an
  admin CLI operation.
- Scope limits: host names, paths, identifiers, and concrete release values
  are withheld.

## Forwarded subcommand and local subcommand execution identity (2026-12-27)

- An owner comment said service-principal access, a licensed external source
  credential, a governed runtime image, and a patch stack were available.
- The caller's local external-service authentication was absent, and the
  caller could not write the service-owned model or image directories. The
  caller was in the service group, but the directory modes denied group write.
- A typed admin subcommand forwarded to the running service submitted a
  scheduler job. The scheduler reported the service principal as the job user.
  The job stayed pending in a low-priority partition, so the staged artifact
  was still absent. That subcommand also used a shared cache that could create
  a second copy. The evidence record requested a cancel or single-copy staging.
- The admin CLI produced a valid dry-run plan for the runtime image build. The
  apply path was a local builder: it ran under the caller identity and had to
  write a directory owned by the service principal with mode 0555. That path
  could not run under the caller, although the forwarded subcommand could.
- The evidence record and a handoff note separated the two paths: complete the
  forwarded staging job or replace it with single-copy staging as the service
  principal, and run the image build and publish as the service principal. They
  also added the repository-side production eligibility at floor 0 and
  regenerated the derived reference page.
- Scope limits: host names, paths, account names, job identifiers, image
  digests, and concrete model names are withheld.
