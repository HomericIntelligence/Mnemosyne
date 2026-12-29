# Notes: tsh-ttl-minutes-not-seconds

Supporting evidence for the main entry. Privacy-checked: no internal
hostnames, repository names, issue identifiers, or account identifiers.

## Source provenance

- Distilled on 2026-12-19 from one session that added a seconds-based
  `--ttl` option (3-day default) to laptop tunnel tooling whose shared
  ProxyCommand builder wraps `tsh proxy ssh`.
- Disposition: create. Corpus checks at delivery time found no merged
  entry and no open pull request covering Teleport tsh flag semantics;
  the only existing `tsh` mention is an unrelated terminal-transport
  usability lesson.

## Verified flag behavior (Teleport v18.11.13 client, v18.11.16 proxy)

- `tsh proxy ssh --help` lists `--ttl=TTL` with the text "Minutes to
  live for a session."
- `tsh --ttl=259200 version` succeeds: a bare integer parses.
- `tsh --ttl=72h version` prints a usage error: duration strings are
  rejected at flag parse, before any connection.
- A malformed target (`u@h:p` with a non-numeric port) surfaced the
  port-parse error after flag parsing, which proves the `--ttl` value
  itself parsed on that invocation.

## Bash arithmetic evidence (canonicalization requirement)

- `$((089/60))` aborts with "value too great for base (error token is
  \"089\")"; under `set -e` inside a command substitution this stops the
  emission.
- `$((0720/60))` silently evaluates as octal to 7, not 12.
- A 20-digit value wraps modulo the 64-bit integer, and `$((10#VALUE))`
  wraps identically; base forcing does not fix width. A length cap (the
  case arm that rejects 8 or more digits) is the working guard.

## Delivered behavior matrix (17 checks, all passed)

| Input at the library seam | Emitted value |
| ------------------------- | ------------- |
| unset (default 259200 s) | `--ttl=4320` |
| 3600 | `--ttl=60` |
| 2592000 (30 days) | `--ttl=43200` |
| `bogus`, `089`, `0`, `-5`, 20-digit value | default `--ttl=4320`, exit 0 |
| 59 (library level) | `--ttl=1` (minute floor) |

Command-level checks: `bash -n`, `shellcheck` (clean), and an
end-to-end emission of one generated ssh-config block whose
`ProxyCommand` line carried `--ttl=4320`.

## Clamp and client-capability limits

- The cluster clamp to the role `max_session_ttl` is documented Teleport
  behavior. A request above the cap gets the cap.
- The older-client failure mode (loud usage error on connect,
  recoverable by lowering or removing the value) is reasoned, not
  reproduced; the verified client already had the flag.

## Clamp-cadence evidence (amendment of 2026-12-29)

- A laptop tunnel serviced one cluster through two login nodes. The ssh
  config requested `--ttl=4320` (3 days, user id from the setup default).
  The role cap, 12 h, cut every forwarded session: drops on forward
  18009 recurred 12.3, 12.4, and 12.3 h apart; forward 18002 recurred
  12.1, 12.3, and 12.5 h apart. The same 12.1-12.5 h cadence persisted
  across four days and every login cycle, including across an 8 h
  profile-certificate expiry gap.
- Nothing else showed that signature: profile-certificate expiry
  killed all tsh sessions at one wall-clock time and kept the watcher
  in its skip branch (documented behavior, not a clamp), and a dead
  node agent blocked repair entirely (documented Teleport error text,
  see `ssh-proxy-node-offline-login-failover.md`). Only the clamp held
  a fixed cadence row-after-row.
- A forward armed before the `--ttl` option existed (built from a plain
  sudo-less tsh profile) carried no lifetime request. It survived more
  than two full profile-cert windows and more than 20 h without a
  drop, spanning two sessions' 12 h cap points. With no request, the
  session follows the profile certificate.
- Removing `--ttl=4320` from the generated block for all forwards ended
  the cadence drops; the watcher then showed healthy cycles with zero
  repairs per pass.

Privacy-listed: no cluster hostnames, account names, or laptop paths
from this session are recorded above; only the interval measurements
and the before/after accumulation behavior are preserved.
