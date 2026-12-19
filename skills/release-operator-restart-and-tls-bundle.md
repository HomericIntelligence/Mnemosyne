---
name: release-operator-restart-and-tls-bundle
description: "Restart or move a host-bound operator service through typed release verbs, and activate an optional TLS remote route. Use when: (1) a login-node admin client reports a refused local socket and the service endpoint record shows a null remote block, (2) a typed operator start or stop refuses for a missing --root, --manifest, or --from-tree option, (3) --from-tree has no executable bin/<cli> or .venv/bin/<cli>, (4) --replace answers already-live and the process and certificate do not change, (5) an issued operator TLS bundle leaves the remote block null until the operator restarts, (6) an admin command fails at transport on one lane while an equivalent lane with a published route reaches the operator and returns a structured policy refusal, or (7) a qualification or proof command is refused on a production lane because it requires a canonical development or main context."
category: tooling
date: 2026-12-18
version: "1.1.0"
user-invocable: false
tags: [operator, release, restart, tls, remote-route, unix-socket, slurm, srun, release-tree, endpoint-record]
---

# Typed Operator Restart and TLS Bundle Activation

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-18 |
| **Objective** | Decide whether to restart or move a host-bound operator service, and activate an optional TLS remote route through the typed release verbs without a failed restart loop. |
| **Outcome** | Operational. The typed operator start/stop contract was mapped: required options, release-tree validation, same-tree replace no-op, and the delay between issuing a TLS bundle and the endpoint publishing a remote route. The host-bound admin route remained the overlapping scheduler step. A cross-lane comparison also separated transport reachability from operation eligibility: a reply from the operator proves the route, and a lane or context refusal needs an allowed context, not another restart. |

A host-local admin socket cannot serve another host. When the endpoint record
shows a null `remote` block, the documented admin route is to run the command
on the serving host. Do not read a null `remote` block as a defect that a TLS
issue and an operator restart must repair. If a restart is actually required,
the typed release verbs have specific preconditions and do not always restart.

Transport reachability and operation eligibility are independent. A published
remote route can carry a request to the operator and return a structured
policy refusal. That reply proves the transport works. The remaining failure
is the operation's lane or context scope.

## When to Use

- An admin client on a login node reports a refused local socket, and the
  service endpoint record shows a null `remote` block.
- A typed `release operator stop` refuses for a missing `--root` or `--manifest`.
- A typed `release operator start` refuses for a missing `--root`, `--manifest`,
  or `--from-tree`.
- A `--from-tree` value is rejected because the tree has no executable
  `bin/<cli>` or `.venv/bin/<cli>`.
- `release operator start --replace` answers `already-live` and the operator
  process and certificate do not change.
- An operator TLS bundle was issued, but the endpoint record still shows a null
  remote block.
- You need to introduce or reload an optional TLS remote route on a running
  operator.
- An admin command refuses at transport on one lane, while the same command on
  another lane with a published TLS+MUNGE route reaches the operator.
- A qualification or proof command reaches the operator but is refused because
  only canonical development or main contexts admit it.
- You suspect a route fault on a production lane after a healthy remote route
  returned a structured policy refusal.

## Verified Workflow

### Quick Reference

```text
Null remote block in the endpoint record
  -> default state, not a defect
  -> run the admin CLI on the serving host (for example, an overlapping
     scheduler step inside the operator-host job)

Typed operator restart
  stop:   --root <root> --manifest <manifest>
  start:  --root <root> --manifest <manifest> --from-tree <tree>
  tree:   must contain executable bin/<cli> or .venv/bin/<cli>
  replace: swaps only a live operator that serves a different tree;
           the same tree answers already-live and does nothing

Operator TLS bundle
  issue:      --cluster <id> --remote-port <port>
  activation: operator start or move
  running operator keeps its old certificate; remote stays null until restart

Transport vs operation eligibility
  local socket refused + endpoint remote null
    -> this lane has no route; do not issue TLS or restart only to test the command
  another lane has endpoint remote + remote_listener ok
    -> send the same read-only status and command there
  structured operator refusal (for example, context scope)
    -> transport works; choose an allowed lane or context
  qualification or proof command
    -> canonical development or main context only; production refuses after dispatch
```

### Suggested Approach

1. **Confirm the route before you change production.** Read the endpoint
   record (or heartbeat). If `remote` is null and the service socket is
   host-local, use the serving-host route. The overlapping scheduler step is
   the default admin route; see [host-bound-admin-cli-overlap-step-release-tree.md](host-bound-admin-cli-overlap-step-release-tree.md).
   Do not issue a TLS bundle or restart the operator solely to change reachability.
2. **Give the typed stop its required inputs.** `release operator stop`
   requires `--root` and `--manifest`. The deployment root identifies the
   operator root, and the manifest binds the release identity.
3. **Give the typed start its required inputs.** `release operator start`
   requires `--root`, `--manifest`, and `--from-tree`. A missing option is a
   usage refusal and changes nothing.
4. **Point `--from-tree` at a tree with an installed client.** The tree must
   contain an executable `bin/<cli>` or `.venv/bin/<cli>`. A bare source
   checkout without a built environment is refused before anything stops.
   Use the release tree that the running operator serves, or the target
   release tree with its built environment.
5. **Expect `--replace` to swap only a different-tree operator.** When the
   target tree equals the tree the live operator already serves, the verb
   answers `already-live` and does not restart the process or load a new
   certificate. A live operator that serves an older tree is not replaced
   unless `--replace` is present.
6. **Run the operator verbs where the operator is bound.** Run them from the
   serving host, not from a login node. From a login node, a typed start can
   re-enter through a systemd user unit on the login node, warn that linger is
   off, and leave the scheduler-node operator unchanged. A typed stop can
   answer `already stopped` while a live operator still serves on the
   scheduler node.
7. **Treat a TLS bundle as staged, not active.** Issuing the bundle writes the
   TLS material and the remote port record, but a running operator keeps its
   old certificate. The endpoint record's remote block stays null until the
   operator starts or moves. Verify that block after the restart, not the
   issue command's exit code.
8. **Verify the final state from the records.** Read the endpoint record after
   a restart (the remote block must be non-null for a published route). For a
   pool drain, read the desired-state record: `pool down` must show
   `in_service: false` and `replicas: 0`. A zero count alone does not prove the
   pool is out of service.
9. **Separate transport proof from operation eligibility.** When one lane has a
   null remote block, do not repair its route to test an operation whose
   allowed contexts do not include that lane. Read the status record on a lane
   that publishes a TLS+MUNGE route: `remote_listener` must report an accepting
   listener. Send the command there. A structured refusal from the operator,
   such as a rule that qualification admits only canonical development or main
   contexts, proves that the route and authorization path worked. Read the
   operation record to confirm that it ended in a failed state with no partial
   effect. Then select an allowed running context or report the blocker. Do not
   issue another bundle or restart the operator for a policy refusal.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Attempt 1 | Issued an operator TLS bundle to fix a null remote block, then tried to restart the operator. | The route is optional and the endpoint stayed null; the issued bundle is staged only. | A null remote block is the default. Use the serving-host admin route unless the owning guide requires a remote route. |
| Attempt 2 | Passed a bare source checkout to `release operator start --from-tree`. | Refused: the tree has no executable service CLI in `bin/` or `.venv/bin/`. Nothing stopped. | The tree must contain the built or installed executable client, not just source. |
| Attempt 3 | Ran `release operator start --replace` with the tree the live operator already served. | The verb answered `already-live`; the process id and tree were unchanged. | Same-tree replace is a no-op, not a restart. Use the tree with the target certificate, or stop/start through the supported path. |
| Attempt 4 | Ran a typed start from a login node for a service bound to a scheduler node. | The verb re-entered through a systemd user unit on the login node and warned that linger was off; the scheduler-node operator still served. | Run operator-bound verbs on the serving host; do not start a competing unit on another host. |
| Attempt 5 | Trusted a typed stop response of `already stopped` while the operator was live. | The stop did not target the live scheduler-node operator; the socket and heartbeat still answered. | Confirm the scheduler job and endpoint freshness before you assume the operator is stopped. |
| Attempt 6 | Ran a qualification or proof command on a production lane whose remote route was healthy. | The operator refused the request with a context-scope rule: the operation admits only canonical development or main contexts. The operation record ended `completed_failed` with no partial effect. | A healthy route is not command eligibility. Check the operation's allowed lane and context scope before you select the target; a policy refusal is not a transport fault. |

## Results & Parameters

### Configuration

```yaml
typed_operator_stop:
  required: [--root, --manifest]
typed_operator_start:
  required: [--root, --manifest, --from-tree]
  from_tree: "directory with executable bin/<cli> or .venv/bin/<cli>"
  replace:
    same_tree: "already-live no-op; process and certificate unchanged"
    different_tree: "replaces a live operator that serves another tree"
operator_tls_bundle:
  issue_required: [--cluster, --remote-port]
  activation: "operator start or move"
  running_operator: "keeps its old certificate; endpoint remote block stays null"
cross_lane_diagnosis:
  no_route: "local socket refused and endpoint remote block is null"
  route_proof: "the operator replies through the published TLS+MUNGE route"
  policy_refusal: "operation record ends completed_failed with no partial effect"
  allowed_lane: "qualification proof requires canonical development or main context"
verification:
  remote_route: "endpoint record remote block is non-null"
  pool_out_of_service: "desired-state record in_service: false, replicas: 0"
```

### Expected Output

- A usage refusal before any change when `--root`, `--manifest`, or
  `--from-tree` is missing.
- A validation refusal, with no stop or start, when `--from-tree` has no
  executable client.
- `already-live` for a same-tree replace, with the operator process and
  certificate unchanged.
- A non-null remote block in the endpoint record only after the operator
  starts or moves with the issued bundle.
- A desired-state record that shows `in_service: false` and `replicas: 0` after
  a successful pool down.
- A cross-lane result that names the transport state separately from the
  operation-eligibility state: an operator reply proves the route, and the
  allowed lane or context resolves a policy refusal.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Shared-cluster inference deployment | Host-bound operator on a scheduler node, typed release verbs, and an optional TLS remote route | The admin route stayed the overlapping scheduler step; the typed start/stop flags, tree validation, same-tree replace no-op, and staged TLS bundle behavior were observed live. See [notes](release-operator-restart-and-tls-bundle.notes.md). |
| Shared-cluster deployment system | One lane without a published route and another lane with a healthy TLS+MUNGE route | The same qualification command reached the operator on the routed lane and failed a context-scope check; the operation record showed `completed_failed` with no partial effect. See [notes](release-operator-restart-and-tls-bundle.notes.md). |

## References

- [host-bound-admin-cli-overlap-step-release-tree.md](host-bound-admin-cli-overlap-step-release-tree.md)
- [unix-socket-shared-fs-host-locality.md](unix-socket-shared-fs-host-locality.md)
- [live-record-hand-fix-typed-remediation.md](live-record-hand-fix-typed-remediation.md)
- [serving-implicit-zero-capacity-pool.md](serving-implicit-zero-capacity-pool.md)
