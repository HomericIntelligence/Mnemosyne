# Notes: Hand-Edited Live Release Record — Typed Remediation

Supporting detail for `live-record-hand-fix-typed-remediation.md`. This file is
not in normal retrieval.

## Observed evidence

- A hand-edited live release record (one pool removed) produced a refusal with
  identical expected and observed identity fields (context id, release id,
  scheduler namespace). The derived runtime identity moved without any printed
  field moving, which is the single diagnostic that separates this from a
  plain context mismatch.
- The release-cut operator step (typed operator start with replace) re-bound
  the service to the edited record. The receipt confirmed the candidate tree
  and the edited record digest.
- An in-allocation gateway restart alone did not re-bind the supervisor's
  retained context. Rolling the gateway generation after the operator relaunch
  did.
- After the restart, the admin service accepted requests again. The pool
  status showed the protected-tier pool degraded with `floor_shortfall: 1` and
  zero replicas. The supervisor did not submit a replica job; the floor
  replica is served through the donation holder lane. The pool was reported
  honestly and was not hand-launched.
- After prod advanced past the candidate the cut ran against, the done
  markers and the gateway generation still describe the older tree. The cut
  must be re-derived against the current prod before any release-cut evidence
  is treated as live state.

## Typed steps (generalized)

- Operator relaunch: the typed release step that starts the operator with
  `--replace` against the candidate tree and the hand-edited record.
- Gateway roll: the typed in-allocation gateway restart (the supervisor is in
  the gateway job).
- Verification: the admin status verb must answer before any pool-state claim.

## Safety notes

- Do not edit the live record again to "fix" the service's refusal. The
  refusal is designed behavior; the edit is outside the typed path.
- Do not re-run the protected-tier pool as a direct launch. The autoscaler
  does not submit replicas for it; the donation lane does.
- Do not treat historical audit logs, the pre-edit backup, or prior release
  records as editable.
