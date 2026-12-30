---
name: release-artifact-dual-surface-publish
description: "Publish one release artifact to two public surfaces with a single digest. Use when a release publishes an artifact to a public root for every lane and as a release asset in production, and either the build or the publish path can diverge between the two surfaces."
category: ci-cd
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [release, artifact, dual-surface, digest, determinism, immutable-release, idempotency, atomic-publish, receipt]
---

# Release Artifact Dual-Surface Publish

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Publish one release artifact to two public surfaces — a public root for every lane and a release asset in production — with a single digest that both surfaces verify. |
| **Outcome** | Operational in one release publish. The build is deterministic, the public-root publish is atomic and idempotent, and the forge path refuses a missing or mismatched additional asset with the same immutable-release discipline as the primary asset. No real publishes were performed in the capture session. |

A release that publishes an artifact to more than one surface can pass one surface while
diverge on the other. Two surfaces read two different bytes, or one surface verifies while the
other silently carries stale or missing content, and the divergence is invisible until a user
downloads. The fix is one artifact, built once from the pinned candidate, published through
every surface, with one digest that every verification step checks.

## When to Use

- A release publishes an artifact to a public root (for example a tooling bundle) and also as a
  release asset in production.
- The release has a read-only publish/verify step that consults an asset, and the artifact set
  grows beyond one asset.
- A step writes an artifact to a shared public destination with concurrent or rerunable writers,
  and the rerun must not destroy the live bytes.
- A done marker is the only record of a step that published, and a rerun cannot tell whether the
  publish completed with the same source.

## Verified Workflow

### Quick Reference

```bash
# Build once, from the pinned candidate, with a deterministic recipe.
tar --owner=0 --group=0 --mtime=@<pinned-epoch> --sort=name -cf - <payload> \
  | gzip -n > dist/<artifact>.tar.gz

# Build twice. The digests must match before any publish.
sha256sum dist/<artifact>.tar.gz

# Publish the same bytes to both surfaces.
```

### Suggested Approach

1. **Build once, from the pinned candidate, with the proven builder.** Use the release's proven
   build script, not a second in-process writer. The builder already reads the pinned candidate
   commit, so the bytes are a function of that commit, not of the worktree.
2. **Pin every build input.** A tarball is not portable unless every input is stable:
   - pin the mtime (`--mtime=@<epoch>`) so no build date leaks into the bytes;
   - pin the ownership (`--owner=0 --group=0`) — GNU tar has no `--uid/--gid`;
   - sort the entries (`--sort=name`) — directory order is not stable without it;
   - compress with `gzip -n` — a plain `tar -czf` embeds the current time in the gzip header,
     so two builds of the same source differ;
   - run the build twice and compare the digests. Byte-identity is the precondition for one
     digest to verify both surfaces.
3. **Publish the same bytes to both surfaces.** The public root and the release asset must
   carry identical bytes and identical digests. Do not build a second "surface-specific"
   variant.
4. **Publish to the public root atomically and idempotently.** Stage to a unique temporary file
   in the destination directory, set the mode, sync the descriptor, atomically replace the
   target, and sync the directory. A rerun that finds a file already carrying the same source
   SHA keeps the file and writes nothing. A rerun that finds a different source SHA does the
   replace through the same atomic path. Never unlink-then-recreate; never write in place.
5. **Record the digest and the source SHA.** Write the receipt JSON next to the evidence
   directory (source SHA, artifact sha256, version, status, time) and have the step's done
   marker record the same two values, read from the receipt. A rerun then detects completion
   and a mismatch is visible.
6. **Apply immutable-release discipline to every asset.** The release asset is a second asset
   beside the primary asset. The published path must refuse a release that lacks the second
   asset, or that carries a mismatched one, with the same next-tag rule as a missing or
   mismatched primary asset. The observation/check step must consult every expected asset,
   not only the first.
7. **Rehearse on a non-production lane before any real publish.** Use an isolated public root
   and a stub forge, and exercise the receipt and done-marker path. The real publish command
   then runs once, at the pinned candidate, with the identical recipe.

### Tool-specific traps

- `tar -czf` alone does not fix the gzip header. Use `gzip -n` (or `tar -zcf - <payload> | gzip -n`)
  so no timestamp enters the bytes.
- GNU tar rejects `--uid=<n>` / `--gid=<n>`; use `--owner=<name|id>` and `--group=<name|id>`.
- Without `--sort=name`, the entry order follows directory order, which differs across runs and
  filesystems. Two builds of the same source then differ.
- `$(stat -f '%Lp' "$file" ...)` (BSD flag first) leaves filesystem garbage in the captured
  output on GNU systems, so the mode comes from garbage. Probe the GNU flag first:
  `stat -c '%a' "$file" || stat -f '%Lp' "$file"`.
- A single "done" marker that carries only a timestamp cannot tell a rerun whether the publish
  completed with the same source. Read the marker from the receipt.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Default `tar -czf` with no mtime pin | The pre-existing builder compressed with the default gzip invocation and left the mtimes unpinned, so the bytes were not stable across builds. | The mtimes, the entry order, and the gzip timestamp are the unstable inputs. | Pin `--mtime=@<epoch>`, `--owner=0 --group=0`, `--sort=name`, and `gzip -n`; verify two builds byte-match. |
| `--uid=0 --gid=0` on GNU tar | GNU tar rejects the `--uid`/`--gid` flag names. | A flag name is a distribution property, not a GNU convention. | Use `--owner=0 --group=0` and confirm the target platform's tar. |
| `stat -f '%Lp'` (BSD first) in the capture | The probe printed BSD filesystem garbage into the variable on GNU, and the mode was read from that garbage. | The two `stat` dialects answer differently. | Probe the GNU flag first and fall back, or probe by platform. |
| Observation consults only the primary asset | A draft release carrying the primary asset but no additional asset passed the check. | The extra surface was never in the check. | Make the observation/check consult every expected asset, gated on the context that expects it. |
| Done marker with only a timestamp | A rerun could not tell whether the publish completed with the same source SHA. | The marker was the only durable record of the step. | Read the sha256 and the source SHA from the receipt into the marker. |

## Results & Parameters

### Configuration

```yaml
build:
  builder: the proven release build script, not a second in-process writer
  mtime: fixed epoch pinned in the build script
  ownership: root via --owner=0 --group=0
  entries: --sort=name
  gzip: -n (never the default timestamp)
publish_public_root:
  staging: unique temp file in the destination directory, sync, replace, sync the directory
  idempotency: same source SHA -> keep existing file and write nothing
  identity: refuse an identity that cannot write the public root
publish_release_asset:
  draft: staged file, digest check, same asset-upload discipline as the primary asset
  published: refuse a missing or mismatched asset with the next-tag rule
record:
  receipt: <run-dir>/<artifact>-receipt.json  # source SHA, sha256, version, status
  done_marker: bundle sha256 + source SHA, read from the receipt
```

### Expected Output

- Two builds of the same source SHA produce identical bytes and identical digests.
- A rerun of the public-root publish with the same source SHA writes nothing and keeps the file.
- The receipt and the done marker carry the identical sha256 and source SHA.
- A published release that lacks the additional asset, or carries a mismatched one, refuses with
  the same next-tag rule as a missing primary asset.
- The observation/check step consults the additional asset when the step expects it.
- A rehearsal on a non-production lane passes without any real publish.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A scheduler-managed model-serving deployment | Release publish that carried a tooling bundle to a public root and a release asset, 2026-12 | Deterministic builds (two builds byte-match), an atomic idempotent public-root publish, a digest-verified forge upload, rehearsal on a non-production lane, and focused unit tests. No real publishes were performed. |

## References

- [Canonical CI Checks for Non-Library Repositories](ci-cd-canonical-check-nonlibrary-repo.md) — the tar
  determinism recipe (its example does not pin the gzip header).
- [Publish a New Top-Level Deployment Artifact](publish-new-top-level-deployment-artifact.md) — atomic publish,
  readiness byte-check, and sibling-set discipline for a deployment root.
- [Immutable Release Publish Target Must Equal the Live Candidate](immutable-release-publish-target-live-candidate.md) —
  the immutable-release discipline that the additional asset inherits.
- [Release Rehearsal Preflight](release-rehearsal-preflight-prior-label-host-pin-stale-path.md) — rehearsal
  traps when the run does not reach the production lane.
