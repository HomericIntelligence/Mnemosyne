# Notes: provider-host-stale-after-tunnel-outage

Supporting evidence for the main entry. All environment-specific identifiers are generalized.

## Incident sequence (verified live)

1. A laptop tunnel fleet (per-row `ssh -L` forwards in one tmux session, re-armed by a launchd
   supervisor) collapsed while the login profile was expired. The supervisor log showed the
   designed sequence: `cycle skipped (profile expired)`, then `profile is back; backoff reset`,
   then per-row re-arm lines (`edge up ...`, `forward ... is healthy`). No setup re-run and no
   forward-session kill was needed; the supervisor recovered every row after re-login.
2. During triage, a bare `lsof -nP -iTCP:<range> -sTCP:LISTEN` sweep printed zero rows and looked
   like total listener loss. Per-PID inspection (`lsof -a -p <ssh-pid> -iTCP`) showed the same
   ssh processes holding `127.0.0.1:<port> (LISTEN)`, and per-port `/healthz` probes answered
   `{"status": "ok", ... "credential_ok": true}`. Decision: treat per-port HTTP answers and
   per-PID socket inspection as ground truth; do not conclude from a bare sweep.
3. A suspected spawn regression (`ssh -N -T <host> -L <spec>`, forward spec after the hostname)
   was disproved by direct probes on scratch ports: both argument orders bound the listener.
   No spawn code was changed.
4. After transport recovery, the agent host listed zero entries for both tunnel-backed providers
   and a real run failed with `Model unavailable: <provider>/<model>`. The provider plugin was
   executed in isolation with a mock host context and registered its full model list with live
   replica counts, proving the plugin, registry, and transport healthy.
5. The long-lived host background service (about 1.6 days old, parented by the desktop app) was
   terminated once; the parent respawned it. Immediately after the restart, the model listing
   showed all provider entries again (34 across two providers, including down-but-selectable
   entries with `0 live` state), and one real chat completion through a live model succeeded.

## Isolation check pattern

Run the provider plugin's registration path without the host service. The mock captures what the
plugin would register; a full model list here plus an empty list in the host proves host-side
staleness, not a plugin defect.

```js
import plugin from "<provider-plugin>/index.js"
let added = null
const ctx = {
  provider: {
    transform: async (fn) => {
      const editor = { add: (x) => { added = x }, remove: () => {} }
      await fn(editor)
    },
    reload: async () => {},
  },
}
const cleanup = await plugin.setup(ctx)
if (cleanup) cleanup()
console.log(added ? added.models.length + " models" : "nothing registered")
```

## Verification limits

- The exact in-memory transition that emptied the host's provider registrations during the outage
  was not root-caused to a code line. The verified facts are: the isolated plugin registers
  correctly, the pre-restart host did not serve the provider, and the post-restart host does.
  Treat the restart as the verified recovery, not as proof of a plugin bug.
- The health probes, isolation check, listing, and live completion were all run after the same
  recovery; no claim is made about earlier states beyond the supervisor log and the observed
  process ages.

## Health status versus request readiness (verified live)

1. A bring-up request for a laptop tunnel fleet found the tunnel supervisor running and four
   armed `ssh -L` forwards listening on loopback. The supervisor `--once` check reported all
   four forwards healthy and repaired zero rows.
2. Health probes answered on all four local ports. Two forwards reported `status: ok` with
   `record_ok: true` and `credential_ok: true`. An authenticated model listing through each of
   those two forwards returned HTTP 200 with live model entries.
3. The other two forwards reported `status: ok` with `record_ok: false` and
   `credential_ok: false`. An authenticated model listing through each returned HTTP 503 with a
   record-unavailable error. The published gateway record path was a symbolic link to a target
   that did not exist, so the edge could not resolve the upstream gateway record.
4. Decision: the listeners, forwards, edge processes, and supervisor were healthy. The fault was
   the missing published discovery record, not the tunnel. Re-arming the forwards or restarting
   the supervisor could not repair it. Report the serving forwards as usable, report the other
   forwards as blocked on the missing record, and route the record repair to its owner.

Verification limit: the health route kept the top-level `status: ok` value while both readiness
subfields were false. A probe that checks only the top-level status cannot distinguish a serving
forward from a non-serving one.

## Upstream address versus tunnel (verified live)

1. A later check found the same fleet healthy: all four forwards listening, the supervisor cycle
   with zero repaired rows, and readiness subfields true on all four. Two forwards served an
   authenticated model listing with HTTP 200. The other two returned HTTP 502 with an
   upstream-gateway error code and a message that the gateway did not answer a complete response.
2. The published record for the failing deployment resolved, and its upstream address resolved to
   a host. A direct request to that host and port from the login node got a refused connection in
   about one millisecond. The same probe against the serving deployment's address returned HTTP
   200. The two deployments had different upstream host and port values in their records.
3. A development deployment's record pointed to yet another host and port. This confirmed that
   upstream addresses are per-deployment, so a comparison must read each record, not assume a
   shared address.
4. Decision: with true readiness, an upstream-gateway error names the upstream address. The
   tunnel, forwards, edge processes, and supervisor were healthy. Re-arming the forwards or
   restarting the supervisor could not repair it. Route the repair to the upstream gateway owner.
5. The upstream gateway was restarted on a new host, and its record was republished with the new
   address. The same forwards then returned HTTP 200 with no re-arm, no supervisor restart, and no
   setup re-run. This shows that the edge reads the record on each request.

Verification limit: the 502 was observed during a restart window, so a single upstream error does
not prove a stale address. Probe the record's address directly, and probe again after the planned
restart.

## Profile renewal and one-shot repair (verified live)

1. A reconnect request after the login profile expired found a valid login status. The supervisor
   log tail still ended with repeated `cycle skipped: tsh profile expired` lines and a
   `next pass in 900s` line. Three of four forward ports were listening, and one forward tmux
   window was missing while three remained.
2. One supervisor `--once` pass repaired four rows. It logged a down warning for each affected
   row, restarted the edge for each, and re-armed each forward. The cycle summary reported
   `healthy (4 repaired)`. No setup re-run or forward-session kill was used.
3. All four forwards then reported top-level health ok with `record_ok: true` and
   `credential_ok: true`. An authenticated model listing through each returned HTTP 200.
4. Decision: after profile renewal, force one repair pass instead of waiting for the scheduled
   interval. The login status command is current profile truth. The log tail can hold older skip
   lines until the next cycle appends new lines. A partial listener set is a normal gap state.

Verification limit: the session did not wait for the scheduled pass, so it does not show whether
that pass would have repaired the same rows. The live evidence is that the forced pass repaired
all rows and all forwards served immediately afterward.
