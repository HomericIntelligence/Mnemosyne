# OpenCode V2 shared-host service port: evidence

## Scope

This note records the session evidence for the main skill. It contains no account names, host names, account ids, or credentials.

## Observed failure

Startup failed with this message in several attempts:

```text
Error: Managed service port 49374 on 127.0.0.1 is already in use by another process. Configure another port with `opencode service set port <port>` and start the service again.
```

The socket table showed a LISTEN socket on `127.0.0.1:49374`. The `ss -p` process column was empty. `/proc/net/tcp` reported a uid that differed from the current uid. The current service was on 49375.

## Defaults in source

- v2.2.5 (installed binary): `latest`, `dev`, `beta`, and `next` use 49374; `local` uses 49375; other channels use `10000 + hash % 50000`.
- v2.4.4 (`packages/cli-rs/crates/local/src/channel.rs`): shared channels use `0xc0de`; `local` uses `0xc0df`; other channels hash into 10000-59999.
- The shared default port did not change between these versions.

## Port selection

- `/proc/sys/net/ipv4/ip_local_port_range` was `32768	60999`.
- The selected port was above both 60999 and 59999 and was free in `ss -tln`.
- A sandbox test with an isolated `HOME` started a service on that port, answered `/api/info`, and released the port on stop.

## Configuration edit evidence

- `opencode service set port 0` failed with `Port must be between 1 and 65535`.
- `XDG_CONFIG_HOME` and `XDG_STATE_HOME` did not isolate the service config in v2.2.5. A test that used them still read the default port from `$HOME` and failed on the shared port.
- An isolated `HOME` did isolate the config and registration.

## Mismatch test

1. In an isolated `HOME`, set port A (49380) and start the service.
2. Edit `~/.config/opencode/service.json` to port B (49381).
3. `opencode api get /api/info` and `opencode service status` still reported the registered URL A.
4. No second service started, and the client did not replace the registration.
5. `opencode service stop` released port A.

This test shows that a persisted config change is safe while a service runs. The new port applies at the next start.

## Test ports

The test used 49380 and 49381 in an isolated home. They are not recommendations.

## Privacy

No user names, host names, account ids, or credentials are included. The OpenCode default ports and the source values are public.

## References

- [OpenCode V2 troubleshooting](https://opencode.ai/v2/docs/troubleshooting)
- [Upstream issue 50672](https://github.com/anomalyco/opencode/issues/50672)
- [Upstream issue 62891](https://github.com/anomalyco/opencode/issues/62891)