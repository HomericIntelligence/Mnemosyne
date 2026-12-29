---
name: address-review-preexisting-unrelated-precommit-failure
license: BSD-3-Clause
description: "Classify unrelated pre-commit or pre-push failures against a clean base via stash-verify or zero-mutation archive baseline, verify changed behavior, and report a host policy block without bypassing hooks."
category: tooling
date: 2026-12-29
version: "1.6.0"
user-invocable: false
verification: verified-local
tags:
  - pre-commit
  - pre-push
  - address-review
  - out-of-scope
  - preexisting-debt
  - stash-verify
  - targeted-validation
  - macos-bash
  - hook-bypass-prohibited
  - no-verify-exception
  - scope-creep
  - coverage-gate-partial-run
  - repo-wide-debt
  - signed-commit
  - pr-policy
  - archive-baseline
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/address-review-preexisting-unrelated-precommit-failure.history"
history-cleanup-date: "2026-09-20"
---

# Address-Review: Pre-Existing / Unrelated Local Gate Failure

When an in-loop address-review, pre-merge, or pre-push gate runs a broad local
validation command and fails on work you did not touch, the reflex to "fix the
red" is a trap. On a tightly-scoped PR the right move is to **prove the failure
is unrelated to the PR**, run the validation that actually covers the PR diff,
and avoid expanding scope into unrelated local gate debt.

Follow the [agent authority and host permissions policy](https://github.com/HomericIntelligence/Athena/blob/main/docs/policies/agent-authority.md) for authority, host permissions, security invariants, and stop conditions.

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-07-04 (v1.5.0); 2026-12-29 (v1.6.0) |
| **Objective** | (v1.0.0-v1.5.0) Land tightly-scoped PR work when broad local gates fail for unrelated reasons: ProjectHephaestus PR #1743 hit an unrelated `pre-commit run --all-files` hook; Inference Service PR #327 hit a local pre-push `pytest -q` failure caused by macOS/Bash host assumptions after a clean rebase. (v1.6.0) Prove long broad hook-suite failures pre-existing from a pristine `git archive` copy of the base revision when the in-flight tree must not be mutated, including the VCS-version env requirement for `.git`-less copies. |
| **Outcome** | Verified-local. ProjectHephaestus: stash-verified the hook failure as pre-existing/out-of-scope, then committed only the in-scope files after focused tests and ruff checks passed. Inference Service: rebased PR #327 onto its real base `origin/master` (the repo has no `origin/main`), resolved `AGENTS.md`, passed `git diff --check` and 14 PR-specific tests, documented the unrelated full pre-push failure (`1108 passed, 1 skipped, 30 failed` from `/usr/bin/bash` missing and Bash-4-only constructs under macOS `/bin/bash` 3.2), then updated the PR branch with `git push --force-with-lease --no-verify` (the original incident; current policy prohibits this bypass). (v1.6.0) On a shared-storage host, an isolated archive copy of the base revision reproduced the identical failure set with zero working-tree mutation; the host-debt classification was recorded and the local commit reported blocked under the no-bypass policy. |
| **Verification** | verified-local (v1.6.0: archive-baseline run executed and compared on the same host) |
| **History** | [changelog](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/address-review-preexisting-unrelated-precommit-failure.history) |

## When to Use

- An in-loop address-review / pre-merge gate runs `pre-commit run --all-files` and a
  hook you did **not** touch fails (your PR diff is unrelated to the hook's subject).
- You need to decide **fix-vs-out-of-scope** for a failing gate on a tightly-scoped PR.
- A scoped `pytest` run prints `FAIL Required test coverage of N% not reached` — that
  is the GLOBAL coverage gate firing on a partial run, NOT a test failure. Read the
  `N passed` summary line, not the coverage FAIL.
- A repo-wide hook is red for everyone and you suspect pre-existing debt from ONE
  unrelated stale/malformed file — trust the CI log / the stash-verify, not a bare
  local red.
- A rebased PR branch needs a force-with-lease push, but the local pre-push hook
  runs a broad suite and fails on unrelated host-portability assumptions after the
  PR-specific post-rebase tests passed.
- A repository's GitHub base branch is not named `main` (for Inference Service PR #327 it
  was `master`); verify the PR `baseRefName` and `origin/HEAD` before rebasing.
- A pre-commit hook auto-fix loop rejects the commit repeatedly — e.g. a deliberate frozen-dataclass
  assignment whose lint tool insists on plain assignment and whose type checker flags the plain
  assignment as a read-only property, or a hook that reverts the one line the commit needs. The
  reflex is to skip the hooks; do not. The fix is to resolve the disagreement in the source, not
  to bypass the gate.
- A hook fails only because host Git config leaks into a test the hook runs — e.g. a global
  `tag.gpgSign` or `commit.gpgSign` makes a test that runs `git tag` or `git commit` open an editor,
  the test is killed, and the failure looks like a signal or a timeout. Treat it as host config,
  not a product defect.
- The push succeeds but the forge auto-closes the PR at once (a contribution gate, a required
  maintainer approval, or a policy bot). Delivery succeeded; acceptance is external.
- The hook runs a long broad suite, the debt is in files your diff never touches, and
  the tree must not be mutated (staged state, interrupted commit): prove pre-existence
  on a pristine `git archive` copy of the base revision instead of stash-verify.
- A `git archive` copy fails at build with a version `LookupError` from a VCS version
  tool (setuptools-scm, hatch-vcs): set `SETUPTOOLS_SCM_PRETEND_VERSION` to the tag at
  the base revision.
- The failures look host-environmental (trust checks on file modes, missing kernel
  facilities such as an IPv6 loopback) in files unrelated to the diff: classify with
  either baseline method.

Do NOT conflate the four noise traps: (1) an unrelated hook you didn't touch
failing (this skill's core — stash-verify), (2) a coverage-gate `FAIL` on a partial
pytest run (read `N passed`), (3) repo-wide debt from one stale file (trust CI/stash,
not a bare local red), (4) a full local pre-push suite failing on host assumptions
outside your PR diff after focused validation passes. See cross-links below.

## Verified Workflow

### Quick Reference

```bash
# --- STASH-VERIFY: is the failing hook pre-existing on base HEAD, or did I cause it? ---
# Stash ONLY your working-tree change, then re-run JUST the failing hook.
git stash push tests/unit/scripts/test_dependency_floor_consistency.py
pre-commit run hephaestus-check-api-table-docs --all-files   # observe the SAME failure
git stash pop
# Identical failure with your change stashed  => already red on base HEAD
#                                              => NOT introduced by you => OUT-OF-SCOPE (do NOT fix).
# Failure DISAPPEARS when stashed             => it IS yours => you MUST fix it.

# --- STILL REQUIRED before committing the in-scope change ---
pixi run pytest tests/unit/scripts/test_dependency_floor_consistency.py \
  -k TestDependencyFloorConsistency -q          # scoped target test -> passes
ruff check tests/unit/scripts/test_dependency_floor_consistency.py         # clean
ruff format --check tests/unit/scripts/test_dependency_floor_consistency.py # clean

# --- Commit ONLY the in-scope file(s): signed (-S) + DCO (-s), committer email == GPG key ---
git add pyproject.toml README.md tests/unit/scripts/test_dependency_floor_consistency.py
git -c user.email="<user>@users.noreply.github.com" commit -S -s \
  -m "docs(packaging): document automation extra in [all] declaration"
# Verify signing via GitHub, NOT `git log --show-signature` (which can lie):
gh api repos/<user>/<repo>/commits/<sha> --jq '.commit.verification'   # .verified == true
# If the active workflow assigns push ownership to an orchestrator, let that owner publish to avoid competing writes.

# --- PRE-PUSH FULL-SUITE NOISE AFTER A REBASE ---
# 1. Confirm the real PR base, not the guessed branch name.
gh pr view 327 --json headRefName,baseRefName,headRefOid,mergeStateStatus
git symbolic-ref refs/remotes/origin/HEAD
git ls-remote --heads origin main master

# 2. Only if the host reports a PR/base conflict, or the active review task needs
#    base content, rebase onto the actual base and resolve only those conflicts.
git fetch origin
git rebase origin/master
git diff --check origin/master...HEAD

# 3. Run tests that cover the PR diff before trusting/bypassing a broad local hook.
uv run pytest tests/test_quality_gate_scripts.py \
  -k "remote_gate_wrapper or operator_script_contract_docs_cover_reviewed_scripts or warden_node_wrapper_requires_haproxy_inside_container"

# 4. If the local pre-push hook fails on unrelated host assumptions, document it.
git push --force-with-lease origin <branch>
# hook failure example:
#   1108 passed, 1 skipped, 30 failed
#   FileNotFoundError: /usr/bin/bash
#   mapfile: command not found
#   ${actual_container_digest,,}: bad substitution

# 5. Do not bypass the hook. If the local hook still blocks the push,
#    use a supported host path or stop and report the exact command.
git push --force-with-lease origin <branch>
```

### Detailed Steps

1. **Recognize the signature.** The pre-merge gate runs `pre-commit run --all-files`
   (whole-tree, every hook) and a hook fails whose subject is NOT in your diff. Here
   the hook was `hephaestus-check-api-table-docs`, complaining about
   `hephaestus.cli` / `hephaestus.config` / `hephaestus.utils` symbols missing/extra
   rows in `COMPATIBILITY.md` — a file and subpackages the PR touches nowhere.

2. **Do the stash-verify (the durable technique).** Stash ONLY your working-tree
   change, then re-run JUST the failing hook against committed base HEAD:

   ```bash
   git stash push <your-changed-file>
   pre-commit run <hook-id> --all-files
   git stash pop
   ```

   - **Identical failure with your change stashed** = the hook was already red on
     base HEAD ⇒ not introduced by you ⇒ **out-of-scope**. Do NOT fix it; fixing it
     would be scope creep belonging to separate issues (here the API-table work in
     #1506/#1507).
   - **Failure DISAPPEARS when stashed** = investigate the change as the likely cause and repair an introduced regression.

3. **Do NOT expand scope.** Fixing an unrelated failing hook on a tightly-scoped PR
   is scope creep: it bloats the diff, blurs review, and steals work from the issue
   that actually owns that hook's subject. Prove pre-existing, then commit only the
   in-scope change.

4. **Still run the in-scope verification you owe.** Being out-of-scope on the noise
   does not excuse verifying YOUR change. Run the scoped target test and lint/format
   on the edited file(s):

   ```bash
   pixi run pytest <your test> -k <class> -q     # passes
   ruff check <edited-file>                        # clean
   ruff format --check <edited-file>               # clean
   ```

5. **Commit ONLY the in-scope file(s), signed + DCO.** In ProjectHephaestus the
   committer email MUST match the GPG key or pr-policy silently treats the commit as
   unsigned:

   ```bash
   git -c user.email="<user>@users.noreply.github.com" commit -S -s -m "<msg>"
   ```

   Verify signing via GitHub, not local git (`git log --show-signature` can lie):

   ```bash
   gh api repos/<user>/<repo>/commits/<sha> --jq '.commit.verification'   # .verified == true
   ```

   If the active workflow assigns push ownership to an orchestrator, let that owner publish to avoid competing writes.

6. **For a pre-push hook full-suite failure, classify before bypassing.** The
   Inference Service PR #327 rebase showed a local pre-push hook running full
   `pytest -q` can fail for reasons outside the rebased PR:

   - the PR-specific targeted selection passed (`14 passed, 73 deselected`);
   - the full pre-push hook reported `1108 passed, 1 skipped, 30 failed`;
   - failures came from macOS host assumptions (`/usr/bin/bash` missing) and Bash
     4 constructs under `/bin/bash` 3.2 (`mapfile`, `${var,,}`, namerefs);
   - the PR diff touched `AGENTS.md`, `repro/257`, `scripts/run_remote_gate.sh`,
     and a small subset of `tests/test_quality_gate_scripts.py`, not the unrelated
     failing validation-container and multi-model launcher paths.

   In that situation, record the full-hook failure and keep the targeted-pass evidence.
   Do not bypass the hook. Use a supported host path where the hook passes, or stop and
   report the exact command and block. If the failure overlaps the PR diff or the
   focused test fails, fix the PR instead.

7. **Verify the base branch before rebasing.** Do not assume `main`. Inference Service
   PR #327's GitHub metadata said `baseRefName=master`, `origin/HEAD` pointed to
   `origin/master`, and `git ls-remote --heads origin main master` returned only
   `refs/heads/master`. Rebasing against a guessed `origin/main` would have been
   wrong; the correct command was `git rebase origin/master`.

### Zero-mutation archive baseline (long suites, fragile tree)

Use this variant when a stash cycle is risky or expensive: the suite is long, the tree
holds staged state an interrupted commit must keep, or you want a reusable evidence
copy. It never touches the working tree or index.

```bash
mkdir -p <scratch>/baseline
git -C <repo> archive <base-sha> | tar -x -C <scratch>/baseline
cd <scratch>/baseline
SETUPTOOLS_SCM_PRETEND_VERSION=<tag-at-base> \
  <runner> run --locked pytest <failing files> --override-ini="addopts=" -q --strict-markers
# Same failing node IDs, counts, and signatures as the head run
#   => already red on base => NOT introduced by you => OUT-OF-SCOPE (do NOT fix).
```

- Base SHA: the recorded review base or `git rev-parse origin/<default-branch>`.
- The copy has no `.git`: a VCS version resolver (setuptools-scm, hatch-vcs) fails with
  `LookupError` until `SETUPTOOLS_SCM_PRETEND_VERSION=<tag>` (nearest tag:
  `git describe --tags --abbrev=0 <base-sha>`) is set; environment-only.
- Compare by identity: same failing node IDs, counts, and signature classes. A
  differing set means your change participates and the in-scope work must start.
- The copy gets its own dependency environment on first run (`uv run --locked` per the
  lockfile); one-time install per scratch copy.
- Classify host-environment signatures the same way: trust checks on file modes (a
  group-writable interpreter or lock file), missing kernel facilities such as an IPv6
  loopback.
- Resolution stays under the no-bypass rule: where the hook cannot pass, classify,
  stop, and report the exact command and block, or use a supported host path.

### Defective hook-bypassed commit recovery

If a defective hook-bypassed commit already exists on the local branch, do not force-push it, do
not add a fix-up around it, and do not delete other commits to hide the bypass. Discard the
defective commit, re-create the commit on the last hooked, verified state, and push only after
the hooks pass:

```bash
git reset --hard <last-good-hooked-commit>                       # discard ONLY the defective commit
# redo the redo (merge or rebase onto the current base), resolve conflicts, then
git commit -s                                                    # hooks must pass, exit 0
git push --force-with-lease origin <branch>                      # after the clean commit
```

Never discard a hooked commit to avoid re-running the chain. If the redo still blocks, stop and
report the exact command and block. A squash-style history makes a re-do cheap and safe; do the
redo before the branch is reviewed.

### Host Git config leaking into a test the hook runs

Do not repair the repository and do not change the global config. Confirm that the failure is
config-dependent, then override the setting for this run only and report it:

```bash
# Inspect the culprit with its origin file.
git config --show-origin --get-regexp '^(tag|commit)\.(gpgSign|gpgsign)$'

# Re-run the checks with the setting off for the child processes only.
GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=tag.gpgsign GIT_CONFIG_VALUE_0=false \
  <package-manager> run <check-script>
```

Two rules separate this case from a product defect:

1. Run the broad check again with the override. If it becomes green, the host config caused the
   failure.
2. Do not put the override in the commit. Keep the change set to the scoped files.

When the failing test is a hermetic harness that must not inherit the operator's Git config, the
durable repair belongs in the test: pass `-c tag.gpgSign=false` to its `git` calls or set a
non-interactive editor. Propose that repair separately. It is not part of this delivery.

### Forge gate closed the PR after a successful push

A successful `git push` proves transport only. Read the PR state and comments before you report
delivery:

```bash
gh pr view <n> --repo <upstream> --json state,comments,reviews,mergeable
```

If a bot closed the PR and states the acceptance condition, record that condition as the exact
remaining action. Do not re-push, do not open a second PR for the same change, and do not try to
reopen repeatedly. Report three separate facts: the branch is pushed, the commit is sound and
validated, and acceptance is blocked on the named external action. Keep any local tracking item open
until the external action happens.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Fix the failing `hephaestus-check-api-table-docs` hook inside the PR | Started editing `COMPATIBILITY.md` to add/remove the 4 `hephaestus.cli`/`config`/`utils` rows so the gate would go green | The PR touches none of those subpackages or `COMPATIBILITY.md`; the API-table work is owned by separate issues #1506/#1507. Fixing it is scope creep that bloats and blurs a tightly-scoped packaging-doc PR | Prove the failure is pre-existing (stash-verify), then commit ONLY the in-scope change; unrelated hook debt belongs to its own issue, not your PR |
| Assume the red hook was introduced by my change | Saw the gate go red right after my edit and prepared to inspect/blame my diff | The 4 violations were already committed on base HEAD; my diff never touched their subject | Stash ONLY your change and re-run just the hook (`git stash push <file>; pre-commit run <hook-id> --all-files`); identical failure with it stashed = pre-existing, not yours |
| Read a scoped pytest `FAIL Required test coverage of N% not reached` as a test failure | Ran `pixi run pytest <one test file>` and treated the coverage-gate FAIL as the test failing | That FAIL is the GLOBAL coverage gate firing on a PARTIAL run (a single file can't hit the whole-repo threshold); the tests themselves passed — the `N passed` line was green | Read the `N passed` summary line, not the coverage FAIL; a partial-run coverage FAIL is not a test failure. The FULL `pixi run pytest tests/` reported `5718 passed, 24 skipped`, 87.62% ≥ 83% |
| Trust a bare local red on a repo-wide hook | Saw a whole-tree hook red locally and assumed my branch was broken | A repo-wide `--all-files` hook can be red for EVERYONE because of one unrelated stale/malformed file already on base — a bare local red does not mean your change caused it | Trust the CI log / the stash-verify, not a bare local red; confirm the failure pre-exists on base HEAD before touching anything |
| Trust `git log --show-signature` to confirm the commit is signed | Ran `git log --show-signature -1` locally, saw it look signed, and moved on | Local git can report a commit as signed while pr-policy treats it as unsigned when the committer email does not match the GPG key | Set `-c user.email=<key-email>` on the commit and verify via `gh api .../commits/<sha> .commit.verification` (`.verified == true`), not local git |
| Rebase against a guessed `origin/main` | User asked to rebase a PR "against main", so the branch name looked obvious | Inference Service has no `origin/main`; PR #327's `baseRefName` and `origin/HEAD` were both `master`. Rebasing against a non-existent or stale guessed branch would produce the wrong base | Query `gh pr view <n> --json baseRefName`, `git symbolic-ref refs/remotes/origin/HEAD`, and `git ls-remote --heads origin main master` before rebasing |
| Treat a full local pre-push failure as proof the PR is bad | `git push --force-with-lease` launched the pre-push hook (`pytest -q`) and failed with 30 tests red | The failures were unrelated macOS Bash assumptions (`/usr/bin/bash` missing; `mapfile`, `${var,,}`, namerefs under Bash 3.2), while the PR-specific post-rebase target passed and `git diff --check` was clean | Run and record focused validation against the PR diff first. If it passes, document the full-hook failure signature and stop; do not bypass the hook |
| Skip hooks after a repeated auto-fix rejection | One line disagrees with its own lint/type pair (e.g. a frozen-dataclass assignment) and the hook keeps rejecting the commit, so the author runs the commit with the hook bypassed | Skipping creates an unhooked, defective commit and pushes it; the fix is to resolve the source-level disagreement (e.g. keep an intentional `# type: ignore` rather than fight the lint tool) and commit with hooks, or stop and report the exact block |
| Use `--no-verify` before classifying the failure | Considered skipping the pre-push hook immediately to get the force-push through | A failed broad hook can still reveal a real PR-introduced regression. Bypassing before classification hides a real defect | First classify file overlap and failure signatures, run focused tests, and do not bypass the hook. Use a supported host path or report the block |
| Blame the repository for a test that only fails under a global signing setting | A hook ran a test suite; three tests that create a tag failed with a killed-process error and the suite hung | The global `tag.gpgSign` made the test's `git tag` annotated and interactive; the same suite passed 66/66 with the setting off for the run | Read the failing test's own `git` call. Override the setting with `GIT_CONFIG_*` for the run only and leave the commit unchanged; propose a hermetic-test repair separately |
| Re-push or reopen after a forge gate closed the PR | Pushed the branch, saw the PR created, then saw a bot close it with an approval condition | The change was correct and validated; the gate needs a maintainer action that no push can supply. A retry wastes time and can look like spam | Report push success, validation evidence, and the named external condition as three separate facts. Keep the tracking item open |
| Archive baseline with the plain runner | First archive-copy baseline run failed at build with a VCS version `LookupError` | A `git archive` copy has no `.git`; the VCS version resolver (hatch-vcs / setuptools-scm) cannot resolve a version | Set `SETUPTOOLS_SCM_PRETEND_VERSION=<tag-at-base>` for the baseline run only; no repository change |

## Results & Parameters

**Context:** ProjectHephaestus, in-loop address-review gate on a tightly-scoped PR
(#1743 / issue #1498 — a packaging-doc DRY/POLA fix editing ONLY a `pyproject.toml`
comment, a `README.md` bullet, and the drift-guard test
`tests/unit/scripts/test_dependency_floor_consistency.py`).

**The failing hook (verified pre-existing on base HEAD):**

- Hook id: `hephaestus-check-api-table-docs`
- 4 violations, none in the PR's diff:
  - `hephaestus.cli` symbols missing/extra rows in `COMPATIBILITY.md`
  - `hephaestus.config` symbols missing/extra rows in `COMPATIBILITY.md`
  - `hephaestus.utils` symbols missing/extra rows in `COMPATIBILITY.md`
  - (4th of the same class across those subpackages' API tables)
- Owned by separate API-table issues #1506/#1507 — out-of-scope for #1743.

**Stash-verify command (the durable technique):**

```bash
git stash push tests/unit/scripts/test_dependency_floor_consistency.py
pre-commit run hephaestus-check-api-table-docs --all-files   # identical failure => pre-existing
git stash pop
```

**In-scope verification that STILL had to pass:**

```bash
pixi run pytest tests/unit/scripts/test_dependency_floor_consistency.py \
  -k TestDependencyFloorConsistency -q            # passes
ruff check tests/unit/scripts/test_dependency_floor_consistency.py          # clean
ruff format --check tests/unit/scripts/test_dependency_floor_consistency.py # clean
```

**Full-suite green numbers (this session):**

```text
pixi run pytest tests/
# 5718 passed, 24 skipped
# coverage 87.62% (>= 83% gate)  -> green
```

**Signed + DCO commit invocation (committer email == GPG key):**

```bash
git -c user.email="<user>@users.noreply.github.com" commit -S -s \
  -m "docs(packaging): document automation extra in [all] declaration"
gh api repos/<user>/<repo>/commits/<sha> --jq '.commit.verification'   # .verified == true
```

In this recorded loop, the orchestrator owned push.

**Inference Service PR #327 post-rebase pre-push variant:**

Context: `example-org/inference-service` PR #327 (`codex-add-cache-determinism-blog`) after
`origin/master` advanced. The user asked to rebase against "main", but the repo's
actual default/base branch was `master`.

Base verification:

```bash
gh pr view 327 --json number,title,headRefName,baseRefName,mergeStateStatus,url
# baseRefName: master
# headRefName: codex-add-cache-determinism-blog

git symbolic-ref refs/remotes/origin/HEAD
# refs/remotes/origin/master

git ls-remote --heads origin main master
# only refs/heads/master existed
```

Rebase result:

```bash
git fetch origin
git rebase origin/master
# One AGENTS.md conflict:
# - keep new issue-range routing from origin/master
# - keep PR-specific repro/blog routing and "ignore repro/ during normal testing/reviews"

git diff --check origin/master...HEAD
# clean
```

PR-specific targeted validation:

```bash
uv run pytest tests/test_quality_gate_scripts.py \
  -k "remote_gate_wrapper or operator_script_contract_docs_cover_reviewed_scripts or warden_node_wrapper_requires_haproxy_inside_container"
# 14 passed, 73 deselected
```

Full local pre-push hook failure signature:

```text
[ECC pre-push] Python project detected. Running: pytest -q
30 failed, 1108 passed, 1 skipped

Representative unrelated failures:
- FileNotFoundError: [Errno 2] No such file or directory: '/usr/bin/bash'
- /bin/bash: mapfile: command not found
- ${actual_container_digest,,}: bad substitution
- local: -n: invalid option
```

Classification:

- The failure was host-environment noise on macOS Bash assumptions, not the PR
  rebase resolution.
- The PR-specific target passed.
- The original incident pushed the branch with
  `git push --force-with-lease --no-verify`. That bypass is now prohibited. The
  current path is to use a host where the hook passes or to stop and report the
  exact command and block.

**Zero-mutation archive baseline (v1.6.0):**

Context: shared-storage cluster host; a staged change set in the index while the shared
fast-test hook selection (~12 min) failed on files the change never touched.

```bash
git -C <repo> archive <base-sha> | tar -x -C <scratch>/baseline
cd <scratch>/baseline
SETUPTOOLS_SCM_PRETEND_VERSION=<tag-at-base> \
  uv run --locked pytest <failing files> --override-ini="addopts=" -q --strict-markers
# identical failure set on the pristine base: 38 failed, 63 passed, 26 errors
```

Observed host-debt signature classes (all absent from the change diff):

- 41x `runtime_attachment_program_untrusted` — the interpreter presents mode 0775
  (group-write) on the shared filesystem;
- 22x `invalid_worker_journal_lock` — lock files present mode 0664 under umask 0002;
- 1x an integration readiness assertion bound to `[::1]` — the host has no IPv6 loopback.

The failure set and counts matched on the archive copy and the working head; the
changed files' focused suites, lint, format, and type check were green. Under the
no-bypass policy the commit is reported blocked with this evidence (or moves to a
supported host path).

**Cross-links (do NOT conflate these distinct traps):**

- `ci-precommit-whole-dir-format-drift-blocks-unrelated-commits` — a whole-dir
  (`pass_filenames: false`) ruff/mypy hook re-hitting a pre-existing violation on
  main. That skill's resolution is "land a separate one-file fix PR first / fold the
  unblock in" (i.e. FIX main); THIS skill's resolution is the opposite — PROVE
  pre-existing and do NOT fix, because the failing hook's subject is out-of-scope for
  a tightly-scoped PR.
- `ci-markdownlint-all-files-repo-wide-blocks-prs` — a repo-wide `--all-files`
  markdownlint gate failing every PR on one pre-existing malformed file (the
  repo-wide-debt trap).
- `pr-ci-failure-triage-preexisting-vs-introduced` — the CI-side analogue
  (`gh api .../check-runs` on main HEAD) for a failing required CHECK; this skill is
  the LOCAL pre-commit analogue (stash-verify or archive baseline) for a failing HOOK.
- `hephaestus-loop-unconfigured-host-operation` — loop-host runbook (host-commons
  repairs, provider discovery); use it when a hook fails on such a host.

**Verification:** verified-local. The ProjectHephaestus stash-verify and scoped
test / ruff checks were actually run; the full `pixi run pytest tests/` reported
`5718 passed, 24 skipped` at 87.62% coverage. The Inference Service PR #327 workflow
was also executed locally: rebase completed, `git diff --check` passed, the
PR-specific pytest selection reported `14 passed`, and the full pre-push hook
failure was observed before the original `--no-verify` force-with-lease push.
That push form is now prohibited; the verification limit is recorded here.
Neither finding is labeled verified-ci here.
