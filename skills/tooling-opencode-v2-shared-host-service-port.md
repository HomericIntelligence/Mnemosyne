---
name: tooling-opencode-v2-shared-host-service-port
description: "Recover an OpenCode V2 background-service start failure when another account or a local connection owns the default loopback port, then persist a per-user port. Use when: (1) startup fails with `Managed service port ... already in use`; (2) two Unix accounts, a host and a host-network container, or WSL mirrored networking share one loopback; (3) no process listens on the port but a connection holds it; or (4) the port must change without stopping a live session."
category: tooling
date: 2026-12-04
version: "1.0.0"
user-invocable: false
tags: [opencode, service, port, loopback, shared-host, multi-user, ephemeral-port, diagnostics]
---

# OpenCode V2 shared-host service port

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-04 |
| **Objective** | Start or recover the OpenCode V2 background service on a host where the default loopback port is not available, and prevent the collision from returning. |
| **Outcome** | Successful. A socket owner was identified by uid, the live service was not interrupted, and a durable per-user port was persisted and verified. |

## When to Use

- OpenCode startup fails with `Managed service port <port> on 127.0.0.1 is already in use by another process`.
- Two Unix accounts, a host and a `--network host` container, or WSL mirrored networking share one loopback.
- `ss -tlnp 'sport = :<port>'` shows a LISTEN socket with no process name.
- `ss -tln` shows no listener, but a connection holds the local port.
- The service must move to a new port, but a live session must not stop.

## Verified Workflow

### Quick Reference

```bash
# 1. Find the socket uid. The process column is empty for another user.
ss -tln 'sport = :49374'
python3 - <<'PY'
for line in open('/proc/net/tcp').read().splitlines()[1:]:
    p = line.split()
    if len(p) > 9 and int(p[1].split(':')[1], 16) == 49374 and p[3] == '0A':
        print('uid', p[7], 'inode', p[9])
PY

# 2. Find a free port above the ephemeral range and above 59999.
cat /proc/sys/net/ipv4/ip_local_port_range
ss -tan 'sport = :<port>'

# 3. Persist the port. This stops the service.
opencode service set port <port>
opencode service start
```

### Suggested Approach

1. **Read the error and identify the owner.** The log line names the port and the host. The `ss -p` process column shows no name when the socket belongs to another account. Read the uid from the socket inode in `/proc/net/tcp` or `/proc/net/tcp6`. Do not stop a process of another account.
2. **Check connections, not only listeners.** A process can hold a local port with an outbound connection and no LISTEN socket. Use `ss -tan 'sport = :<port>'`. A fixed default port can fall inside the ephemeral range.
3. **Know the defaults.** OpenCode V2 uses one fixed port for each shared channel. The `latest`, `dev`, `beta`, and `next` channels use 49374 (`0xC0DE`). The `local` channel uses 49375. Other channel names hash into 10000-59999. Version 2.4.4 keeps these values, so an upgrade does not move the port.
4. **Select a durable port.** Use one stable value for the account that is:
   - above the top of `/proc/sys/net/ipv4/ip_local_port_range`;
   - above 59999;
   - not 49374 or 49375.

   On a typical Linux host the free band is 61000-65535. Derive the value from the account id, for example `base + uid % (65535 - base + 1)` with `base` above both limits. Check that the port is free on the node.
5. **Choose the activation method.** `opencode service set port <port>` stops the running service. To keep a live session, edit `~/.config/opencode/service.json` directly: keep the password, change only `port`, write atomically, and keep mode 0600. The file format matches the `service set` output.
6. **Expect a safe mismatch.** The client reads the live registration at `~/.local/state/opencode/service.json` on Linux. A persisted config port that differs from the registered URL is safe. The client connects to the registered service. The new port applies at the next service start.
7. **Activate and verify.** Run `opencode service restart` when a restart is acceptable. This disconnects the current TUI. Check `opencode service get` for the persisted port, `opencode service status` for the live URL, and `opencode api get /api/info` for the serving process.
8. **Test a port without touching the live service.** Use an isolated `HOME`. Do not use `XDG_CONFIG_HOME` or `XDG_STATE_HOME` for isolation. In v2.2.5 the service config and registration stay under `$HOME`. Set the port, start the service, probe it, and stop it.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Upgrade | Move from 2.2.5 to 2.4.4. | The 2.4.4 CLI uses the same `0xC0DE` value for shared channels. | A version upgrade does not remove the shared default port. |
| Port 0 | Run `opencode service set port 0`. | The command rejects it: `Port must be between 1 and 65535`. | Select an explicit free port. |
| XDG isolation | Set `XDG_CONFIG_HOME` and `XDG_STATE_HOME` for a test service. | The service still used the real `$HOME` config and the default port. | Isolate a test with `HOME`, not the XDG variables. |
| Stop the holder | Stop the process that owns the default port. | It belongs to another account. You lack authority to stop it. | Change your port. Do not stop another account's service. |

## Results & Parameters

### Configuration

```json
{
  "password": "<unchanged>",
  "port": "<free-port>"
}
```

- File: `~/.config/opencode/service.json`
- Mode: `0600`
- Keep the existing password value.

### Expected Output

```text
$ opencode service get
{
  "port": <free-port>
}

$ opencode service status
http://127.0.0.1:<free-port>

$ opencode api get /api/info
{"version":"...","urls":["http://127.0.0.1:<free-port>"],...}
```

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| OpenCode V2 | v2.2.5 on a shared Linux host; v2.4.4 source check | [notes](tooling-opencode-v2-shared-host-service-port.notes.md) |

## References

- [OpenCode V2 troubleshooting](https://opencode.ai/v2/docs/troubleshooting)
- Upstream issue: [hardcoded default port locks out a second client on shared loopback](https://github.com/anomalyco/opencode/issues/50672)
- Upstream issue: [default port collides with ephemeral TCP source ports](https://github.com/anomalyco/opencode/issues/62891)
- Related skill: [tooling-opencode-v2-service-health-api](tooling-opencode-v2-service-health-api.md)