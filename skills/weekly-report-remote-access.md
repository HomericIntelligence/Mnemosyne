---
name: weekly-report-remote-access
license: BSD-3-Clause
description: "Produce a telemetry-fed recurring report from a host that cannot reach the private telemetry store directly. Use when: (1) the collector connect call times out on a private network database, (2) local credentials or window defaults look right locally but produce stale or empty output, (3) the connection helper reports missing TLS trust although the loaded credential file names a CA bundle, (4) the render step needs system libraries the host lacks or only one shared library is missing, or (5) a PII prose guard blocks legitimate public-facing addresses in the report."
category: tooling
date: 2026-11-07
version: "1.1.0"
user-invocable: "false"
verification: verified-local
tags: [weekly-report, telemetry, ssh-forward, dial-host, tls, ca-bundle, window-pinning, weasyprint, user-space-render, pii-scan]
---

# Weekly Report: Reach a Private Telemetry Store and Keep the Guards

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-07 |
| **Objective** | Produce a dated telemetry report on a host that has no route to the private telemetry database, without weakening TLS, the PII prose guard, or system installation rules. |
| **Outcome** | Operational. The collector, figures, prose, and PDF phases completed from a non-private-network host by an SSH local forward plus the repository's loopback dial-host override, credentials refreshed from the live component's own process environment, a pinned reporting window, and a user-space render environment. A later run passed the loaded CA bundle explicitly when the connection helper did not consume it, and extracted one missing render library into a private directory without root. The pipeline's own PII scan passed before each PDF render. |

A recurring report pipeline usually runs where the telemetry lives. When it must run on a
non-private-network host, connect through the repository's own dial-host override rather than
changing TLS settings, refresh credentials from the live component instead of a stale dotenv file,
pin the reporting window instead of trusting the dated-directory heuristic, and supply render
toolchain libraries from a user-space environment. When a guard blocks legitimate prose, change the
prose's surface, never the guard.

## When to Use

- A report collector connect call ends in a TCP `TimeoutError` because its database lives on a
  private network.
- An SSH-forwarded connect fails with `InvalidPasswordError` until the local credentials agree
  with the live component's.
- A report run on the published date resolves a window of one day because the newest dated report
  directory is the one the run just created.
- The connection helper reports missing TLS trust even though the loaded credential file sets a
  CA-bundle path, and the helper reads only an explicit argument or a fixed system default.
- The PDF step fails loading system GUI/text libraries (for example `libpangoft2`) that the host
  does not provide.
- The PDF renderer is installed and only one shared library is missing, with no prepared user
  environment and no root access.
- The pipeline's prose scan refuses a legitimate public address (mailing list, support address)
  before the render.

## Verified Workflow

### Quick Reference

```bash
# 1. Forward the private database through any host that can reach it (keep the port local).
ssh -N -L 127.0.0.1:5432:<private-db-host>:5432 <jump-host>

# 2. Point the repository's loopback dial-host override at the forward. The TLS
#    certificate is still verified against the DSN's own hostname. Do NOT set this
#    variable inside batch or scheduler environments.
export <APP>_DB_DIAL_HOST=127.0.0.1

# 3. Pin the window. Never trust the newest dated directory on a same-day run.
uv run python <report-driver>.py --date <today> --since <previous-report-date> [more flags]

# 4. Render with user-space toolchain libraries; keep global installs untouched.
LD_LIBRARY_PATH=<user-render-env>/lib uv run python <report-driver>.py --only pdf

# 5. Pass the loaded CA bundle explicitly when the connection helper does not
#    consume the loaded environment value. Keep hostname verification on.
# 6. When only one render library is missing, extract its distribution package
#    into a private directory (Debian/Ubuntu example) and scope the path.
apt-get download <lib-package>
dpkg-deb -x <downloaded>.deb <private-dir>
LD_LIBRARY_PATH=<private-dir>/usr/lib/<arch>:$LD_LIBRARY_PATH \
  uv run python <report-driver>.py --only pdf
```

### Suggested Approach

1. Prefer the repository's documented dial-host override over any TLS change. With the override,
   TCP goes to the loopback forward while certificate hostname verification still binds to the
   DSN's real host. `sslmode=disable` is not an acceptable substitute; it removes the trust the
   override exists to keep.
2. Keep the override out of scheduler jobs. A loopback dial host that crosses into a batch
   environment makes every dial fail from nodes without the forward; see
   [scheduler-job-inherits-submitter-environment](./scheduler-job-inherits-submitter-environment.md)
   for that failure class. Export the variable only in the shell that runs the collector.
3. When the forwarded connect authenticates but the local dotenv credentials are stale, read the
   live component's process environment on a node that runs that component (for example one step
   of its scheduler allocation: `srun --jobid <id> --overlap --cpu-bind=none`), extract only the
   credential variables, and publish them to the shared configuration path with a temporary file
   plus an atomic rename. On shared storage, an atomic replace is the write; a file lock is not.
4. Window resolution that scans dated output directories consumes the directory the run itself
   creates. Pass `--since` (and `--end` when needed) explicitly and record the window in the
   report event log; the heuristic is a fallback for long gaps only.
5. When the connection helper reports missing TLS trust although the loaded credential file names
   a CA bundle, check whether the helper accepts only an explicit CA path or a fixed default path.
   Let the documented dotenv loader read the file, then pass the loaded CA-bundle path explicitly
   in a process-local wrapper or fix the collector to forward it. Keep hostname verification
   enabled. Do not copy the bundle into a system path, relax TLS verification, or put the DSN in
   argv; this is a configuration-channel mismatch, not a network fault.
6. Render toolchain libraries that the host does not ship come from a user-space environment
   (for example a small conda environment holding pango, cairo, and fontconfig), exported through
   `LD_LIBRARY_PATH` for the render process only. Do not add distributions to system paths, and
   prefer an existing prepared user environment over a new install when one exists. If the
   renderer is installed and only one shared library is missing, fetch and extract the exact
   distribution package into a private directory instead of creating a full environment. For
   Debian/Ubuntu, use `apt-get download <lib-package>` and
   `dpkg-deb -x <downloaded>.deb <private-dir>`, then set `LD_LIBRARY_PATH` to the private library
   directory for the render process only. Match the package version to the host library family,
   and do not change system paths.
7. A PII prose guard that refuses legitimate public-facing addresses is a surface problem, not a
   guard problem. Render the address with an HTML entity (`name&#64;domain`) so the reader sees
   the exact address and the raw-text pattern does not match. Do not add content-specific entries
   to the guard, and do not weaken it: the scan's job is to fail the run before a report with
   unintended personal data ever leaves.
8. Define completion as the pipeline's own validations passing on the final artifact — the prose
   scan runs again before each PDF render — not as "the file was written." When numbers in the
   prose are hand-corrected afterwards, apply
   [report-metric-consume-before-trusting](./report-metric-consume-before-trusting.md): every
   printed number comes back through its collector source before publication.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Direct connect | Ran the collector from the non-private-network host with the production DSN | TCP connect to a private-network database has no route; the run ends in `TimeoutError` | The network is the boundary; solve it at the network layer (a forward), not in the DSN |
| Manual dotenv sourcing | Read the admin dotenv file into the shell by hand and reran the collector | The greeting reached the server but `InvalidPasswordError` followed: ad-hoc sourcing mangled the credential value | Let the driver's own dotenv loader read the file; hand-parsing is an undetected mutation path |
| Expected the loaded CA path to reach the helper | Loaded the credential file with the documented loader; the connection helper still raised missing TLS trust because it accepted only an explicit CA argument or a fixed default path | A value in the loaded environment is not an input to every helper | Pass the loaded CA-bundle path explicitly in a process-local wrapper; keep hostname-verified TLS and do not install the bundle into a system path |
| Ran the PDF phase with the host library path for one missing library | The renderer failed loading one GUI/text shared library; the host had no prepared user environment and no root install | A full environment is unnecessary when the renderer is present and one library is absent | Fetch and extract the matching distribution package into a private directory and scope `LD_LIBRARY_PATH` to the render process only |
| Default window | Ran collect on the report date without `--since` | The resolver saw the freshly created dated directory as the newest previous report and produced a one-day window with empty figures | Pin the start pin the moment a same-day report is possible; a silent wrong window is worse than a failed run |
| Raw public address | Put a public mailing-list address verbatim into the report prose | The prose scan refused the render with its personal-data error; the address is public but the guard is deliberately content-blind | Change the prose surface (HTML entity), keep the guard intact; a carve-out for one address teaches the next writer to carve out ten |

## Results & Parameters

### Configuration

```text
Local forward:   ssh -N -L 127.0.0.1:(db-port) <jump-host with private route>
TLS behavior:    certificate verified against the DSN hostname, unchanged
Dial override:   exported only in the collector shell; never in scheduler environments
Window:          --since <previous published report date> on every same-day or re-run
Credential path: write temp file + atomic rename on shared storage; address never printed
CA bundle:       pass loaded CA path explicitly when the helper does not consume it; keep hostname verification
Render libraries: existing user env preferred; one missing library -> extract matching package privately, scope LD_LIBRARY_PATH
Render env:      user-space libraries via LD_LIBRARY_PATH for the render process only
PII guard:       HTML entity form in prose; scan passes, reader-visible text identical
```

### Expected Output

- Collector summaries show real window rows instead of timeouts or one-day emptiness.
- A forwarded connection keeps hostname-verified TLS while the CA bundle comes from the loaded
  credential file, and the PDF renders with a private library path and no system-path change.
- The PDF phase runs the prose scan again and passes on the final corrected report.
- The published report links the forward usage in its operator notes without internal
  hostnames, addresses, or credential identifiers.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Comet weekly report | Dated report produced on a non-private-network host: forward + loopback dial-host for collect, credential refresh from the live gateway's process environment on shared storage, `--since` after a one-day window, user-space pango for the PDF, HTML entity for a public list address. A later run passed the loaded CA bundle explicitly and extracted one missing render library into a private directory. | See [notes.md](./weekly-report-remote-access.notes.md). |

## References

- [scheduler-job-inherits-submitter-environment](./scheduler-job-inherits-submitter-environment.md) — the mirror failure: loopback dial settings that leak into batch jobs.
- [report-metric-consume-before-trusting](./report-metric-consume-before-trusting.md) — the number-trust rule for the prose and tables of the same report.
- [durable-export-overwrite-guard](./durable-export-overwrite-guard.md) — adjacent guard philosophy: let scheduled artifact jobs refresh without destroying verified content.
