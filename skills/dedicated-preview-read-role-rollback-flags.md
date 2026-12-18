---
name: dedicated-preview-read-role-rollback-flags
description: "Isolate an identity-scoped read-only preview with a dedicated column-scoped database role, and remove new CLI flags before rollback. Use when a shared dashboard process adds a preview with different data authority or rollback must restore an older revision."
category: architecture
date: 2026-12-16
version: "1.0.0"
user-invocable: false
verification: verified-ci
tags:
  - least-privilege
  - read-role
  - dashboard
  - preview
  - migration
  - rollback
  - feature-flags
  - jwt
---

# Dedicated Preview Read Role and Flagged Rollback

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-16 |
| **Objective** | Add identity-scoped preview reads without widening a shared operational role or breaking rollback. |
| **Outcome** | Operational. Focused tests and real-database role/denial tests verified the split role and rollback prerequisites. |

A preview in a shared dashboard process often needs less data authority than classic pages, but a new role and new CLI flags change deployment order. Separate the preview read pool and role, restore classic grants with their own additive migration, and remove preview-only flags before restoring an older revision.

See [supporting evidence](./dedicated-preview-read-role-rollback-flags.notes.md) for generalized validation details.

## When to Use

- Adding a per-user or administrator preview to an existing shared dashboard process.
- The new views need identity mapping and read-only operational data while classic pages use a broader shared database role.
- A database migration adds grants guarded by role existence.
- The new revision requires CLI flags that the previous revision does not parse.
- A review finds the implementation trusts an email header, widens a shared role, or leaves a failed preview pool able to stop the classic process.
- A fresh database must keep both preview queries and classic queries working with separate roles.

## Verified Workflow

### Quick Reference

```bash
# 1. Provision the dedicated role before migrations.
psql "$ADMIN_DSN" -X <<'SQL'
CREATE ROLE preview_reader NOLOGIN;
\password preview_reader
ALTER ROLE preview_reader LOGIN;
SQL

# 2. Apply additive migrations before deploying the new revision.
migrate --plan
migrate

# 3. Deploy and observe the code without preview-only flags.
deploy-viewer --plan
deploy-viewer
observe-viewer

# 4. Enable preview flags only after code deployment succeeds.
# Append flags to the existing service command; preserve other arguments.
# Restart and verify the classic route and the denied preview route.

# 5. Roll back safely: remove preview-only flags first, then restore.
# Remove flags -> daemon-reload -> restart -> invoke rollback.
```

### Suggested Approach

1. **Authenticate identity at the request boundary.** Verify a signed identity assertion against the configured issuer, audience, and keys. Never trust a caller-supplied email header. Require exactly one case-insensitive row match in the user store. Re-read the authorization role on every request. Return safe 401/403/503 responses with `Cache-Control: private, no-store`.
2. **Give the preview its own pool and role.** Use a dedicated read role and a separate connection pool. Give the new role only the columns and tables that preview queries read. Keep the classic pool, role, and routes separate. Read the role DSN from an owner-only file: one line, regular file, single link, restrictive mode, passed by file path. A missing or failed preview pool must deny or degrade only the preview.
3. **Restore classic grants separately.** Do not widen the preview role so that a shared role can serve classic pages. Add a separate additive migration for classic fields and tables that current classic queries read. Keep paths, configuration, and other excluded fields denied. Warn when a role is absent instead of silently skipping grants.
4. **Test from an empty database with roles first.** Create both roles, apply all migrations, then run every query for its own role. Assert denied sensitive columns and tables for the narrow role. Test owner-only file rejection for a group-readable file, directory, symlink, hard link, oversize input, multi-line input, and invalid UTF-8. Test that a failed preview pool does not stop the classic pool.
5. **Deploy code before enabling new flags.** Apply migrations first so the new revision passes its schema check. Deploy and observe without the new flags so the old behavior remains available. Then install owner-only credentials, append the preview flags to the existing service command, reload, restart, and verify both classic and preview routes.
6. **Remove new flags before rollback.** The previous revision's argument parser rejects unknown flags, and rollback restarts the service with the same unit. Remove the new flags, reload the unit, restart, then restore the previous revision. Do not blindly revoke pre-existing grants. Roll back grants only after confirming which ones the migration owned.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Trusted forwarded email from a loopback proxy | Used an email header as request identity | A loopback peer does not prove which proxy header an external client supplied; the header is not authority by itself | Verify a signed identity assertion and re-resolve the role from the database |
| Widened the shared classic read role for preview reads | Added preview grants to the existing dashboard role | Classic pages needed broad fields, so the preview received metadata, errors, and unrelated tables | Use a dedicated column-scoped preview role and pool |
| Narrowed the shared role without restoring classic grants | Changed existing grants to the preview role only | A fresh database lost access used by classic pages | Add a separate additive migration for classic read grants |
| Created console pool failure as a startup stop | Let a preview pool failure abort the whole dashboard lifespan | Classic routes went down because the preview backend was unavailable | Catch preview pool failure, log the type, leave the preview pool absent, and preserve classic startup |
| Left new CLI flags during rollback | Restored the previous revision with the updated unit | The previous parser rejected the new flags and the service did not start | Remove new flags and reload before rollback |
| Replayed grant SQL after cloning an already migrated database | Created roles and ran migrations manually on a migrated clone | The role-existence guard path in the real fresh-database migration order was not proven | Create roles first, then apply all migrations on an empty database |

## Results & Parameters

### Configuration

Use a dedicated role and a separate read pool:

```text
role: preview_reader
privilege: SELECT only
scope: columns and tables read by preview queries
dsn-source: owner-only regular file, one line, path passed as CLI flag
fail-mode: preview denied or degraded; classic process remains available
```

Service flags must be appended to the existing command, not replace its arguments. The same rule applies when the service command changes later.

### Expected Output

- Missing preview role causes an explicit migration warning.
- Preview route without a valid assertion returns 401 with private no-store cache headers.
- A mapped ordinary user sees only that user's view; a mapped administrator sees the administrative view.
- Unmapped or duplicate email mapping is denied.
- Classic queries pass under the classic role; preview queries pass under the preview role; excluded columns fail permission checks.
- Rollback succeeds only after preview-only flags are removed.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| General pattern | Multi-role preview and classic dashboard deployment | CI position and denial tests plus focused tests; see [notes](./dedicated-preview-read-role-rollback-flags.notes.md). |

## References

- [NATS server authentication and authorization hardening](./nats-server-auth-authz-hardening.md)
- [Dashboard rollup freshness anchor timeout](./dashboard-rollup-freshness-anchor-timeout.md)
- [Release rehearsal preflight prior-label host pin stale path](./release-rehearsal-preflight-prior-label-host-pin-stale-path.md)
