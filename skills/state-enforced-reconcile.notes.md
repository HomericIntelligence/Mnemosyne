# State-Enforced Reconcile — Supporting Notes

Generic evidence from the source session. No internal names, hosts, or identifiers.

- Fixture shape: one registry, 12 rows, 4 enabled / 8 parked. The repair loop
  originally emitted all rows; after the filter, only the 4 enabled rows were
  emitted. Port reuse stayed correct for parked rows because a separate
  port-view still read every retained row.
- Shared-endpoint false-positive probe: two equivalent restarts of the same
  shared resource, one by an owner whose install succeeded and one by a user
  whose install was absent. The probe on the shared port succeeded on both
  attempts, so the first reported success and the second reported success
  even though its restart failed. Verifying as the owner showed the true
  state.
- The config projection ended up carrying both enabled and parked rows after
  the change. A narrowed setup run that re-enabled one row preserved the
  other rows' config and ports.
