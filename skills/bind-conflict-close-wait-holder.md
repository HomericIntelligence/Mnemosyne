---
name: bind-conflict-close-wait-holder
description: "Diagnose an EADDRINUSE bind failure when the port looks free: a bound non-LISTEN socket holds the local binding. It can be a CLOSE-WAIT accepted connection, or an outbound connection that took the listen port as its ephemeral source port. The holder can be invisible without privilege. Use when: (1) a service launch dies at socket bind with Address already in use, (2) a LISTEN-only socket check reports the port free, (3) ss, lsof, or fuser show no owner for the port, or (4) retries keep failing on the same port while node resources sit idle, or (5) the listen port is inside the ephemeral port range."
category: debugging
date: 2026-12-30
version: "1.1.0"
user-invocable: false
tags: [bind-conflict, EADDRINUSE, CLOSE-WAIT, ephemeral-port, source-port, ip_local_reserved_ports, socket-states, port-block, shared-node, ss, lsof, diagnosis, read-only-first]
---

# Bind Conflict From a Close-Wait Holder the Tools Cannot See

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Find who blocks a port when bind fails with EADDRINUSE but the port looks free, and choose a recovery path. |
| **Outcome** | Two holder shapes were seen: a CLOSE-WAIT accepted connection with an invisible owner, and outbound connections that used the listen port as their source port. The second case recovered when the workload moved to another port. |

## When to Use

- A service launch fails at socket bind with `EADDRINUSE` ("Address already in use").
- A LISTEN-only check (`ss -ltn`) reports the port free between failures.
- `ss -tanp`, `lsof -i`, or `fuser` show no owner for the port.
- A daemon keeps retrying launches against the same port. Every retry fails the same way while the node's accelerators sit idle.
- A replacement job is queued and can land back on the same node.
- A service listens on a port inside the ephemeral range, on a node that also runs clients with many or pooled outbound connections.

Do not use this entry for `EADDRNOTAVAIL` ("Cannot assign requested address") on outbound connect. That is ephemeral port exhaustion. See [outbound-port-exhaustion-close-wait-leak](outbound-port-exhaustion-close-wait-leak.md). Both failure modes can coexist on one node.

## Verified Workflow

### Quick Reference

```bash
# All states, not just LISTEN. A bound non-LISTEN socket also holds the port.
# Replace the port number in each command. Filter on the LOCAL port: a plain
# grep also matches rows where the port is only the peer's port.
ss -tanp 'sport = :8080'
ss -tan | awk 'NR>1 {print $1}' | sort | uniq -c   # counts by state
cat /proc/sys/net/ipv4/ip_local_port_range          # ephemeral range on the node
cat /proc/sys/net/ipv4/ip_local_reserved_ports      # ports the kernel does not hand out
```

```python
# Nondestructive bind proof: bind without listen, then close.
# Replace PORT with the blocked port.
import socket
PORT = 8080
for label, opts in (("plain", ()), ("reuseport", (socket.SO_REUSEPORT,))):
    s = socket.socket()
    try:
        for o in opts:
            s.setsockopt(socket.SOL_SOCKET, o, 1)
        s.bind(("0.0.0.0", PORT))
        print(label, "BIND-OK")
    except OSError as e:
        print(label, "FAIL", e.errno, e.strerror)
    finally:
        s.close()
```

```bash
# Privileged holder identification (node administrator or job owners).
sudo ss -tanp state close-wait
sudo lsof -nP -i :8080
```

```bash
# Prevention (root). Reserve the service listen ports. This affects new
# allocations only; it does not free a port that a connection already holds.
sysctl -w net.ipv4.ip_local_reserved_ports=8080,8090-8099
```

### Suggested Approach

1. Recheck the port in all states. A LISTEN-only check under-reports. An accepted-connection socket in CLOSE-WAIT still holds the local address:port binding and blocks a new bind. Observed: a plain bind and an `SO_REUSEPORT` bind both failed with EADDRINUSE while the holder was present. Do not assume the reuse flag rescues you; the conflicting socket does not carry it for this purpose.
2. Prove the block nondestructively with the bind probe. Bind without listen, then close immediately. If both variants fail, something holds the binding even though nothing listens.
3. Read the holding socket, and first decide its direction. The local address is the blocked binding.
   - **Accepted connection** (the port was served): the peer is the client, with an ephemeral peer port. A small nonzero Recv-Q means the holder never read pending data — a hung or abandoned server, not a healthy listener.
   - **Outbound connection** (the port is a source port): the peer port is some other service's listen port, the blocked port is inside `ip_local_port_range`, and the row can be ESTABLISHED. Nothing is hung. The kernel gave the listen port to a client.
4. Accept the visibility boundary. Socket tools attribute a process only when your user can read the owner's process entries. Empty `users:(...)`, `fuser`, or `lsof` output means "the holder is invisible to you", not "there is no holder". The owner is usually a different user or a separate PID namespace such as a container. Escalate to a node administrator or the node's job owners for a privileged check.
5. Turn the peer address into a lead. Resolve the peer IP to a node name through reverse DNS or the cluster inventory. The client may have belonged to a job that has since ended. This narrows the search. It is not a conclusion.
6. Timeline the block against your own attempts. Compare the first failed bind with the era of each workload generation using step logs and scheduler accounting. A ledger record marked unrecorded or unknown proves only that the current daemon's memory is empty. It does not prove the resource is free, and it does not prove the record's process is the holder.
7. Choose a recovery path with the owner:
   - Free the port: privileged identification, then reap or restart the holder. A pooled client can hold its connection for days; a restart of a request router or gateway affects its users.
   - Stop the cause of a source-port collision: reserve the listen ports, or move them below the ephemeral range.
   - Move the workload: re-register or re-place the slot on another node or port. A placement that takes the next port block after repeated failed starts recovers on the same node, with no change to the client or the kernel.
   - Let the scheduler place a replacement elsewhere. Verify placement constraints first. A ledger row that pins the port keeps hitting the blocked port when a retry lands on the same node.
8. Do not restart-loop a daemon against a held port. Every retry fails the same way. Backoff only delays the same outcome and hides the real blocker.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Conclude the port was free | A LISTEN-only `ss -ltn` grep between failures reported nothing on the port. | A CLOSE-WAIT accepted-connection socket holds the binding but is not LISTEN. | Recheck in all states (`ss -tan`) before calling a port free. |
| Identify the holder unprivileged | `ss -tanp`, `fuser`, `lsof`, host `ps` filtered for the engine runtime, and container-runtime process probes, all from the affected daemon's own allocation. | The holder belonged to a different user or a hidden PID namespace. Every tool returned empty. | Empty output means invisible, not absent. Escalate to a privileged check. |
| Call a source-port collision momentary | The all-state list from another moment showed no listener, so a short-lived holder was assumed. | Pooled outbound connections still held the port about 7 and 12 minutes after the failed bind. | Query by local port and read the holder before you predict that a retry will succeed. |
| Grep the port number across all rows | A short slice of `ss -tan` output filtered on the port number. | Rows where the port was the peer port filled the slice and hid the local holder. | Use `sport = :PORT`. |
| Attribute the block to the tracked workload | The most recent failed workload record was treated as the orphaned holder. | Scheduler accounting and step-log timestamps showed that record's process had ended on another node hours earlier. | Timeline the record's node and era before attributing a conflict. |

## Results & Parameters

### Configuration

No configuration. The copyable parameters are the probe outputs and their meanings:

```text
bind probe, plain bind     FAIL EADDRINUSE  -> a socket holds the local binding
bind probe, SO_REUSEPORT   FAIL EADDRINUSE  -> the holding socket lacks the reuse flag
ss -tanp: CLOSE-WAIT row, Recv-Q > 0, no owner -> hung or abandoned server; holder invisible
ss -tanp: LISTEN row with owner               -> active listener; stop or move it through its owner
ss -tanp: local PORT -> peer service port      -> source-port collision; check ip_local_port_range
```

### Expected Output

- While the holder exists: the bind probe prints `FAIL 98 Address already in use` for both variants; the all-state check prints the holding socket with its peer.
- After the port is freed: the bind probe prints `BIND-OK` for both variants; the next service launch binds on the first try.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An internal multi-model inference gateway | Production donation-slot diagnosis, December 2026 | A compute node's engine port stayed blocked across eight launch attempts. The all-state check found a CLOSE-WAIT holder with one unread segment and no visible owner. The peer address resolved to a second node. A stale ledger record first misdirected the diagnosis. Privileged identification was handed to the node owners. See [notes](bind-conflict-close-wait-holder.notes.md). |
| An internal multi-model inference gateway | Engine launch failure on a node shared with the request router, December 2026 | A bind failed with `EADDRINUSE` on a port inside the ephemeral range. Later all-state checks showed outbound connections with that local port. The state at the instant of failure was not captured. After two failed starts, placement moved to the next port block, and the third start served requests. |

## References

- [Outbound port exhaustion from leaked CLOSE-WAIT sockets](outbound-port-exhaustion-close-wait-leak.md) — sibling failure mode: outbound `EADDRNOTAVAIL` from ephemeral exhaustion.
- [Serving pool replica outage diagnosis](serving-pool-replica-outage-diagnosis.md) — scheduler-accounting classification for replica loss and launch failures.