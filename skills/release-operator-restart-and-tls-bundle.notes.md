# Notes: release-operator-restart-and-tls-bundle

## Evidence

A live multi-cluster deployment had a host-bound operator on a scheduler node.
A login-node admin client saw a refused local socket. The endpoint record
showed a null remote block and a fresh heartbeat from the serving host.

### Observed behavior

- `release operator-tls issue --cluster <id> --remote-port <port>` printed a
  generation, port, CA digest, and a warning that a running operator keeps its
  old certificate until the next start or move.
- After issue, the endpoint record still had a null remote block.
- `release operator stop` without `--root` and `--manifest` refused as a usage
  error.
- `release operator start` without `--from-tree` refused as a usage error.
- `release operator start --from-tree <bare source checkout>` refused: the
  tree has no executable service CLI in `bin/` or `.venv/bin/`.
- `release operator start --from-tree <installed release tree>` (same tree as
  the live operator) reported `already-live`; the before and after receipts
  showed the same process id and tree.
- A login-node start attempted to re-enter via a systemd user unit and warned
  that linger was off and that the operator serves on another host.
- Running the admin CLI as an overlapping scheduler step inside the
  operator-host job reached the host-local socket and completed a pool down.
- The pool desired-state record then showed `in_service: false` and
  `replicas: 0`.

### Scope limits

- Host names, paths, identifiers, and service names are withheld. The
  scheduler-step method and the option contract are general.

## Cross-lane transport and policy refusal branch (2026-12)

- One production lane had a refused local socket, a fresh heartbeat from the serving host, and a null remote block in its endpoint record.
- An equivalent production lane published a TLS+MUNGE remote block. A read-only status through that route reported an accepting remote listener and an active operator slot.
- A qualification command sent through the working route reached the operator and returned a structured refusal: qualification requires a canonical development or main context. The operation record reported `completed_failed` with no partial effect.
- The allowed target lane had no live operator, so the proof did not run. No TLS issue, restart, or other production change ran for this observation.
- The transport failure on the first lane and the policy refusal on the second lane have different repair paths. A route repair does not make a disallowed lane valid.
