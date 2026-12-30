# Notes: Comet Operator Administrator Credential Authority

Supporting evidence for `comet-operator-admin-credential-authority.md`. Account
names, host names, path details, and key identifiers are generalized on
purpose.

## Verified live evidence (2026-12-17 to 2026-12-21)

### Production lane

- The deployment context lane was `production`, and the operator used its
  database credential authority.
- A saved ordinary-user key returned the expected user from `comet whoami`
  with exit 0.
- The deployment had an active administrator credential record. The
  `comet-admin status` handshake authenticated and returned exit 0 with the
  operator host, active slot, and `remote_listener` state `ok`.
- After the recovery restart changed the active slot and operator host, the same
  non-owner account again received exit 0 from `comet-admin status`; both slot
  endpoints published distinct TLS+MUNGE ports and verified with TLSv1.3 from
  a second host.

### Non-production lane

- The deployment context lane was a non-production rehearsal lane. Its operator
  selected the offline filesystem credential authority.
- The gateway accepted the saved database-source ordinary-user key: `whoami`
  exited 0 with the expected user and reported a non-service key.
- The same key failed the operator `administrator.context` handshake for both
  administration and enrollment: response `ok=false`, `error_code=unauthorized`.
  The request reached the operator over the TLS+MUNGE route, so this was an
  authority refusal rather than a socket, TLS, or MUNGE failure.
- Read-only inspection showed the lane key cache contained only an offline
  source row for the account; the database partition was not served for
  authentication in the offline authority path. The production database key
  was valid at the gateway but was not a lane-local offline credential.
- The saved pending administrator record was not active and had a candidate key
  ID different from the enrollment grant's claimed key. The claim command
  returned a generic credential/enrollment refusal. No auth file was edited.
- The operator root and credential directories were owned by the service
  account and were not writable by the administrator account; an overlap step
  in the service-owner job was also denied by scheduler permissions. The
  documented recovery boundary was a service-account offline key issuance and
  secure handoff.

### Verification pattern

- Always clear inherited `COMET_*` and `SLURM_*` variables, use the installed
  deployment tree's client and explicit canonical context path, and report only
  non-secret key IDs and metadata.
- A gateway `whoami` success is not proof of operator administrator authority.
  Compare the lane authority, the key source, and the administrator-level
  binding before you change a credential or request a new key.
