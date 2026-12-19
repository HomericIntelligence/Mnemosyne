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
