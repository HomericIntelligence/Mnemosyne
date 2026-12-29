---
name: automation-session-naming-pr-scoped-not-commit-scoped
license: BSD-3-Clause
description: "Scope deterministic agent session IDs to the durable artifact and resolve Claude transcripts only across registered worktrees of the caller's exact Git checkout. Use when repository-root and linked-worktree callers create duplicate sessions, call sites cannot share one working directory, same-slug checkouts need isolation, or historical same-family transcripts need deterministic resume behavior without migration."
category: architecture
date: 2026-12-29
version: "2.1.0"
user-invocable: false
verification: verified-local
tags:
  - automation
  - claude-session
  - session-resume
  - session-id
  - deterministic-uuid
  - transcript-resolution
  - checkout-family
  - git-worktree
  - porcelain-z
  - cwd-mismatch
  - fail-closed
  - same-slug-collision
  - provider-isolation
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/automation-session-naming-pr-scoped-not-commit-scoped.history"
history-cleanup-date: "2026-09-20"
---

# Artifact-Stable Session IDs with Checkout-Scoped Transcript Lookup

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Preserve artifact-stable session UUIDs while letting repository-root and registered-worktree callers in one Git checkout find the same Claude transcript without exposing transcripts from unrelated same-slug checkouts. |
| **Outcome** | Successful — focused tests verify checkout-scoped IDs, lifecycle lookup across worktree removal, replacement, recreation, and sibling callers, Git-failure fallback, and a real root-to-worktree resume path. |
| **Verification** | verified-local — focused and guard tests pass; Ruff and mypy pass. Remote CI validation is not recorded in this entry. |

## When to Use

- A deterministic Claude session key such as `(repo, issue, agent, model)` is stable, but turns still start fresh because one caller uses the repository root and another uses a linked worktree.
- The create/resume probe derives Claude's JSONL location from `cwd`, so identical UUIDs map to different on-disk project directories.
- Multiple invocation families cannot reliably carry one canonical `cwd` through every stage, compatibility wrapper, and post-merge fallback.
- A worktree is removed, replaced, or recreated at the same path between turns, and the same checkout family must still find an existing transcript.
- Historical duplicate transcripts already exist under two or more registered worktrees and callers must choose one consistently without deleting or migrating user data.
- Two unrelated checkouts have the same repository slug, issue number, agent role, model, and therefore the same artifact key; neither checkout may inspect or resume the other's transcript.
- Session lookup must remain safe when Git is unavailable, the supplied `cwd` is not a repository, repository discovery times out, or ambient Git repository selectors point elsewhere.
- Claude needs checkout-family transcript resolution while Codex, Pi, or another direct-session provider must keep its existing path.
- You are adding regression coverage for worktree lifecycle, sibling-caller lookup, or cross-caller resume behavior.

## Verified Workflow

### Quick Reference

Keep artifact identity and checkout identity separate from storage lookup:

```text
session UUID = UUIDv5(artifact key, checkout identity)
transcript path = encode(session UUID, exact cwd)

Artifact identity remains stable.
Checkout identity is shared by the repository root and its linked worktrees.
Storage lookup expands only to registered worktrees of the explicit cwd's Git repository.
```

Use this minimal contract:

```python
from __future__ import annotations

from hashlib import sha256
import os
from pathlib import Path
import subprocess
import uuid

_REPO_ENV_KEYS = (
    "GIT_DIR",
    "GIT_WORK_TREE",
    "GIT_INDEX_FILE",
    "GIT_COMMON_DIR",
    "GIT_OBJECT_DIRECTORY",
    "GIT_ALTERNATE_OBJECT_DIRECTORIES",
)


def _git_env() -> dict[str, str]:
    env = os.environ.copy()
    for key in _REPO_ENV_KEYS:
        env.pop(key, None)
    return env


def checkout_identity(cwd: Path) -> str:
    """Return one identity for the repository root and its linked worktrees."""
    resolved_cwd = cwd.resolve()
    try:
        result = subprocess.run(
            [
                "git",
                "-C",
                str(resolved_cwd),
                "rev-parse",
                "--path-format=absolute",
                "--git-common-dir",
            ],
            check=True,
            capture_output=True,
            env=_git_env(),
            text=True,
            timeout=5,
        )
        identity_path = Path(result.stdout.strip()).resolve()
    except (OSError, subprocess.SubprocessError):
        identity_path = resolved_cwd
    return sha256(os.fsencode(identity_path)).hexdigest()


def session_uuid(
    repo: str,
    issue: int | str,
    agent: str,
    model: str,
    *,
    cwd: Path,
) -> str:
    """Return a deterministic UUID scoped to the artifact and checkout family."""
    artifact_key = f"{repo}_{issue}_{agent}_{model}"
    return str(
        uuid.uuid5(
            uuid.NAMESPACE_DNS,
            f"{artifact_key}@{checkout_identity(cwd)}",
        )
    )


def transcript_path(uuid_str: str, cwd: Path) -> Path:
    """Encode Claude's exact cwd-specific transcript path."""
    encoded_cwd = str(cwd.resolve()).replace("/", "-").replace(".", "-")
    return Path.home() / ".claude" / "projects" / encoded_cwd / f"{uuid_str}.jsonl"
```

Wire the resolver only into Claude's pre-invocation create/resume probe:

```python
sid = session_uuid(repo, issue, agent, model, cwd=cwd)
transcript = resolve_transcript_path(sid, cwd)
create = not transcript.is_file()

mode_args = (
    ["--session-id", sid]
    if create
    else ["--resume", sid]
)
```

### Detailed Steps

1. **Keep the artifact key stable.** Scope the deterministic name and UUID to `(repo, issue, agent, model)`. Do not add cwd, worktree path, branch SHA, or live trunk SHA. Changing the tuple abandons existing transcript IDs and defeats cross-turn reuse.

2. **Fold a collision-resistant checkout identity into the UUID.** Run `git -C <explicit-cwd> rev-parse --path-format=absolute --git-common-dir`, resolve the path, hash it, and include that hash in the UUID input. The repository root and linked worktrees share the Git common directory, so they share the UUID. If discovery fails, hash the resolved cwd. Always supply the explicit invocation cwd to the UUID builder; do not leave session IDs unscoped by accident.

3. **Retain the exact cwd encoder.** `transcript_path(uuid, cwd)` remains the single representation of Claude's storage convention. Replace both `/` and `.` in the resolved path with `-`. The encoding is lossy, so the checkout-scoped UUID filename is the isolation boundary. First use still creates under the caller's exact cwd path.

4. **Discover the checkout family from the explicit cwd.**
   - Run `git -C <explicit-cwd> worktree list --porcelain -z`.
   - Parse NUL-delimited fields and consume only fields that begin with `worktree `.
   - Resolve, deduplicate, and sort returned roots.
   - Include the resolved explicit cwd even when Git discovery fails.
   - Use a short timeout such as five seconds.
   - Remove ambient repository selectors such as `GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, `GIT_COMMON_DIR`, and object-directory overrides. Keep unrelated Git settings.
   - If the caller supplies a deadline callback, pass it as a keyword-only argument and check it before and after Git discovery.

5. **Construct candidates only from registered roots.** Map the same UUID through `transcript_path` for the exact cwd and each registered worktree root. Never glob `~/.claude/projects/*` and never search by UUID across all Claude projects.

6. **Choose duplicates deterministically.** Lexicographically sort existing same-family candidate paths and select the first. Repository-root and worktree callers then choose the same historical transcript even if earlier bugs created duplicates. Do not delete, merge, or migrate transcripts.

7. **Fail closed.** If Git is unavailable, cwd is not a repository, discovery fails, or the subprocess times out, return only the exact-cwd candidate. This preserves first-create behavior and cannot reveal an unrelated checkout.

8. **Centralize the behavior at the Claude boundary.** Replace only the transcript probe that selects `--session-id` versus `--resume`. Do not add session state to pipeline jobs or stage handoffs, and do not infer repository identity from ambient process cwd.

9. **Keep provider boundaries intact.** Codex, Pi, and other direct-session providers remain outside the Claude JSONL resolver unless their storage contracts independently require it.

10. **Preserve failure semantics.** After resume/create mode selection, allow invocation failures to propagate. Do not catch a failed `--resume` and retry with `--session-id`, because that turns transient failures into silent context loss.

### Regression Matrix

| Test | Setup | Required assertion |
| ------- | ------- | ------- |
| Root transcript, removed worktree | Transcript exists under repository root; recorded worktree is removed and a replacement worktree exists | Resolver called from the replacement returns the root transcript |
| Removed managed predecessor | Transcript exists under repository root; caller uses a replacement worktree | Resolver selects the root transcript |
| Recreated worktree at same path | Transcript exists under a worktree; caller uses the recreated worktree | Resolver returns that worktree transcript |
| Sibling worktree | Transcript exists under the main checkout; caller uses a sibling worktree | Resolver selects the main-checkout transcript |
| Registered family, root-created | Transcript exists under repository root; caller is worktree | Both callers resolve the root transcript |
| Registered family, worktree-created | Transcript exists under worktree; caller is repository root | Both callers resolve the worktree transcript |
| Same-slug unrelated checkout | Foreign checkout has the same artifact key; local family has no transcript | Resolver returns local exact-cwd path and ignores the foreign JSONL |
| Historical duplicates | Two same-family candidates exist | Every caller selects the same lexicographically first path |
| NUL parser | Mock `--porcelain -z` output with multiple `worktree ` records | All roots are parsed and sorted |
| Explicit Git scope | Ambient `GIT_DIR` and `GIT_WORK_TREE` are set | Command uses the supplied `git -C` cwd and scrubbed environment |
| Git failure | `git` is missing, cwd is not a repository, exit is nonzero, or discovery times out | Resolver returns the exact-cwd path; checkout identity falls back to resolved cwd |
| Real two-caller path | Root caller creates turn 1; worktree worker job runs turn 2 | First argv has `--session-id`; second has `--resume` with the same UUID |
| Provider isolation | Codex or Pi direct-agent paths run | Existing session APIs remain unchanged |
| Resume failure | Existing transcript is selected and Claude returns failure | Failure propagates; no create retry occurs |

Test the real seam and match the mock contract:

- Install checkout-identity and discovery patches before you compute the deterministic UUID. The UUID folds checkout identity, so an earlier computation can produce a different value.
- Give fake discovery functions the same keyword-only deadline callback signature as the implementation. A fixed-arity lambda fails with `TypeError`.
- Create the transcript at a path derived from the mocked registered roots. Do not seed the transcript only at a removed predecessor path that is not a current candidate.
- For a worker-pool turn, set the explicit external workspace binding on the job. The worker rejects a job without a workspace before it calls the agent.
- When porting a regression test from a reference branch, map it to current implementation seams. If current code catches the Git failure inside the discovery helper, patch the subprocess failure at that boundary instead of expecting the helper to raise. Do not add a production shim for a symbol or behavior that exists only in the reference branch.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ------- | ------- | ------- |
| Commit-scoped UUID | Included the live trunk SHA in the deterministic session tuple | Every trunk update minted a new UUID and abandoned the previous transcript | Key sessions to durable artifact identity, including model when model isolation matters |
| Same-cwd-only remediation | Required every caller sharing a session key to pass one identical cwd | It fixed known paths but recurred when repository-root and worktree callers diverged | Centralize transcript lookup at the Claude boundary; treat registered worktrees as one checkout family |
| Global UUID glob | Searched `~/.claude/projects/*/<uuid>.jsonl` for an existing transcript | Unrelated same-slug checkouts can share the deterministic UUID and expose or resume foreign context | Generate candidates only from registered worktrees of the exact cwd |
| Ambient cwd or marker walk | Inferred repository family from process cwd or walked generic ancestor markers | Automation can run from another checkout, and nested worktrees or meta-repositories make markers ambiguous | Seed discovery from the explicit invocation cwd and let Git identify registered roots |
| Changed the stable key to include cwd | Added cwd or worktree identity to avoid transcript collisions | Existing transcripts became unreachable and root/worktree turns could no longer share context | Keep artifact identity and storage lookup as separate concerns |
| Migrated or deleted duplicate JSONLs | Tried to canonicalize historical same-family transcripts | Destructive migration risks data loss and races with active Claude sessions | Sort candidates deterministically and leave user data untouched |
| Resume-to-create fallback | Retried a failed `--resume` as `--session-id` | A transient failure silently forked context and caused repeated recreate cascades | Propagate failures after mode selection |
| Only encoded artifact identity in the UUID | Used the artifact tuple as the UUID input without checkout identity | Lossy cwd encoding lets unrelated checkouts collide in one transcript directory | Fold a collision-resistant checkout identity into the UUID before lookup |
| Copied a reference-branch test seam | Patched a helper to raise or referenced an internal symbol that current code does not expose at that boundary | The test failed at setup or asserted behavior absent from the current implementation | Map each ported test to the current seam and observable failure; do not add shims for stale reference tests |
| Hard-coded discovery mock signature | Used a fixed-arity lambda and computed the UUID before installing identity patches | The resolver passes a keyword-only deadline callback, and the UUID used unpatched checkout identity | Match keyword-only callback signatures and compute identity-derived values after patches |

## Results & Parameters

### Stable identity versus storage lookup

```text
session UUID = UUIDv5(f(repo slug, issue, agent role, model), checkout identity hash)
transcript path = encode(session UUID, exact cwd)

Artifact identity remains stable.
Checkout identity is shared by the repository root and its linked worktrees.
Storage lookup expands only to registered worktrees of the explicit cwd's Git repository.
```

### Discovery contract

| Parameter | Value |
| ------- | ------- |
| Checkout identity command | `git -C <resolved-cwd> rev-parse --path-format=absolute --git-common-dir` |
| Checkout identity fallback | Hash of the resolved cwd when Git discovery fails |
| Git worktree command | `git -C <resolved-cwd> worktree list --porcelain -z` |
| Environment | Existing process environment with repository selectors (`GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, `GIT_COMMON_DIR`, and object-directory overrides) removed |
| Timeout | 5 seconds per Git discovery; optional keyword-only deadline callback checked before and after discovery |
| Candidate scope | Exact cwd plus roots registered to that Git repository |
| Duplicate selection | Lexicographically smallest existing candidate path |
| Failure fallback | Exact cwd-encoded path; checkout identity falls back to resolved cwd |
| Global search | Forbidden |
| Migration or deletion | None |
| Provider scope | Claude only |

### Focused verification commands

Use the project's package manager and the paths for the changed test files:

```bash
<package-manager> run pytest <session-resolver-tests> <cross-caller-resume-tests> -v
<package-manager> run ruff check <changed-test-files>
<package-manager> run mypy <changed-test-files>
```

The reference verification recorded 47 focused tests and 144 guard tests passing, with no Ruff or mypy issues. See [supporting notes](./automation-session-naming-pr-scoped-not-commit-scoped.notes.md) for the verification record and test-seam details.

### Rollback boundary

The lookup change is reversible at one call site: restore Claude's probe from `resolve_transcript_path(sid, cwd)` to `transcript_path(sid, cwd)`. No transcript migration exists to undo, and the deterministic UUID stays checkout-scoped. This rollback stops cross-worktree transcript sharing until the resolver returns.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Local verification suite | Session resolver lifecycle and cross-caller resume tests | verified-local — 47 focused tests, 144 guard tests, Ruff and mypy pass; remote CI result not recorded. See [notes](./automation-session-naming-pr-scoped-not-commit-scoped.notes.md). |
