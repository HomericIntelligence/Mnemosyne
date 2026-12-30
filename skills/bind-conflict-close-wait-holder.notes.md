# Notes: bind-conflict-close-wait-holder

Supporting evidence for the main entry. All names, hosts, paths, job identifiers, and counts are generalized.

## Source case shape

- A donation-managed serving pool runs engine daemons on shared compute nodes. Each daemon launches engine steps inside its own scheduler job.
- One node's engine port was blocked for the whole observed window. Eight consecutive step launches failed at the engine's socket bind, each about 100 seconds after launch, within one daemon job generation.
- The all-state socket check found exactly one row on the port: CLOSE-WAIT, local address on the node, an external peer address with an ephemeral source port, Recv-Q 1. No LISTEN row existed on the port.
- Unprivileged attribution failed five ways: the `ss -tanp` process column, `fuser`, `lsof`, host `ps` filtered for the engine runtime, and container-runtime process probes.
- The peer IP resolved to a second cluster node through reverse DNS. A job was running there at observation time; the connecting client may have belonged to an earlier job.
- A ledger record marked "unrecorded" initially suggested a leaked engine from the same slot. Scheduler accounting and step-log timestamps showed that record's step had ended on a different node seven hours earlier. The record was a red herring.
- Recovery was handed to the node owners with three options: free the port (privileged identification), deregister the slot, or let the scheduler place the unpinned replacement elsewhere. The replacement job carried no node request, so placement was the scheduler's choice.

## Socket-state notes

- A socket in CLOSE-WAIT keeps its local address:port binding until the owner closes it. The owner is alive; the peer has closed.
- Recv-Q > 0 on the held socket means the owner never read data the peer sent before closing. This is consistent with a hung or abandoned server.
- SO_REUSEPORT allows multiple binds only when every conflicting socket carries the flag. The new bind still failed with EADDRINUSE while the CLOSE-WAIT holder was present.
- TIME-WAIT behaves differently. Do not conflate the two states when reading `ss` output.

## Verification limits

- The holder was never identified in-session. Privileged tools were unavailable, and no new scheduler allocation existed on the affected node to run probes.
- The peer client was not identified. Its job may have ended before observation.
- Socket-state behavior was confirmed by observation on one node and by the failure of both bind variants. It was not re-verified on other kernel versions.

## Second case shape: the listen port used as a source port

- An engine step failed at socket bind on a compute node that also ran the request router of the gateway.
- A list of LISTEN ports taken a few minutes later did not contain the engine port.
- About 7 and 12 minutes after the failure, the all-state check showed two rows with the engine port as the local port: one ESTABLISHED connection from the router to a service port on another host, and one CLOSE-WAIT connection from a second service process to a service port on the same node.
- The node had the Linux default ephemeral range (32768-60999) and no reserved ports. The engine port was inside that range.
- The owners were visible because the check ran as the same user inside an allocation on the node.

Recovery:

- The first two starts failed at the same bind, about 12 minutes apart.
- The placement logic takes the next port block after two consecutive failed starts on one block. The third start used that block, bound, and served requests.

Verification limits:

- The socket table was not read at the instant of the failed bind. The cause is the best explanation of the evidence, not a captured fact.
- Port reservation and a move below the ephemeral range were not exercised. They come from the Linux `ip_local_reserved_ports` and `ip_local_port_range` settings.
