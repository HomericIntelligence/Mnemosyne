---
name: testing-shared-host-env-pinning-and-baseline
description: "Run a permission-sensitive repository test suite reliably on an unmanaged shared host and attribute failures correctly. Use when: (1) a suite fails in a shared login shell while hosted CI is green, (2) mode- or ACL-checking tests fail with Errno 95 or 0775-versus-0755 mismatches, (3) a one-shot tool opener shows the suite green while direct runs stay red, (4) pre-commit and other spawned hooks cannot resolve the repository's own tool binaries, (5) a required commit gate runs that suite and cannot pass on this host for any change, (6) the change that would repair the gate is itself blocked by the gate, or (7) one checkout of the repository is green where a sibling checkout is red on the same host, or (8) a trust guard refuses deployment or temp paths with shared-write or unsafe-identity errors that no umask pin can reach, or (9) several candidate branches need local validation against one baseline, or (10) unrelated candidates fail with the same node IDs, a complete checkout or a short temp path is required, or a full-profile process reaches the session timeout, or (11) a mode check rejects a checked-in file while `git status` is clean, or (12) an exact event or drift-log count fails by one after an overlong temp path triggers a recorded fallback."
category: testing
date: 2026-10-09
version: "1.5.0"
user-invocable: false
tags: [shared-host, environment-pinning, umask, tmpdir, xattr, path, uv, pre-commit, test-baseline, pre-existing-failures, phantom-failures, pytest, hpc, multi-session, scratch-worktree, commit-gate, structural-block, self-unblocking-gate, cross-checkout-identity, virtualenv-base-interpreter, environment-divergence, test-attribution, ancestor-chain, shared-write-bits, tmpdir-relocation, batch-validation, baseline-set, failing-node-ids, complete-clone, partial-clone, temp-path-length, session-timeout, shard-coverage, index-mode-drift, socket-path-bound, fallback-event]
---

# Shared-Host Test Environment Pinning and Failure Baseline

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-09 |
| **Objective** | Reproduce trusted test results on a shared, unmanaged host, and separate pre-existing environment failures from change-caused failures before any repair. |
| **Outcome** | Successful. Under one pinned environment (`umask`, `TMPDIR`, `PATH`), more than a dozen phantom local failures disappeared, every suspected regression was either pre-existing on clean HEAD or environment-only, and hosted PR checks stayed green. |

## When to Use

- A repository test suite fails in a shared login shell while hosted CI (or a package-clean run) is green.
- Mode- or ACL-checking tests fail with `PermissionError`, `OSError: [Errno 95]`, or 0775-versus-0755 style mismatches.
- A one-shot tool opener (for example `uv run`, a CI wrapper, or an IDE task) reports the suite green while direct runs in your shell stay red — or the other way around.
- `git commit` or another spawned hook aborts with a tool-resolution error even though the tool is installed in the repository environment.
- A required commit gate runs the suite and fails for every change on this host, so no commit can be created.
- The change that would repair the gate is itself blocked by that gate.
- One checkout of the repository is green where a sibling checkout is red, and you are about to name test order, a missing fixture, or your change as the cause.
- A fail-closed trust guard refuses a deployment root or a pytest `tmp_path` family with a shared-write or unsafe-identity message, and the mode it names belongs to an ancestor directory, not to anything the run created.
- A mode check rejects a checked-in file as group- or world-writable while `git status` stays clean and the on-disk mode differs from the index mode.
- An exact event or drift-log count fails by one, and the extra entry records a temp-path fallback from an overlong temp root.
- You are about to blame your change for failures you have not yet reproduced on clean HEAD.
- Hosted CI is disabled or unavailable, and you must validate several candidate branches locally.
- Two or more unrelated candidates fail with the same node IDs, or the same count of failures.
- A complete checkout or a short absolute temp path is required, and a partial clone, a worktree `.git` file, or a long temp root fails the suite.
- A full-profile run reaches the runner's hard session limit, and you must split it into shards.

## Verified Workflow

### Quick Reference

Pin the environment once per session, then run every validation command under it:

```bash
umask 022                            # shared hosts often default to 0002
export TMPDIR=/tmp                   # scratch filesystems can lack listxattr/setxattr
export PATH="$PWD/.venv/bin:$PATH"   # one-shot runners and spawned hooks start a different PATH

# Trust guards that walk the TMPDIR ancestors refuse every group/other write
# bit above the leaf. Relocate to an owner-only root and verify the chain:
install -d -m 0700 "$HOME/<tmp-root>" && export TMPDIR="$HOME/<tmp-root>"
p="$TMPDIR"; while [ "$p" != / ]; do stat -c '%a %U %n' "$p"; p="$(dirname "$p")"; done

# Baseline before attribution: clean HEAD, detached scratch worktree, same pinned env.
git fetch origin
git worktree add --detach /tmp/<name>-baseline origin/main
cd /tmp/<name>-baseline && <same test subset>   # count pre-existing failures
# Only the failure delta over this count belongs to your change.
```

### Suggested Approach

Recognize the environment split first. Green hosted CI plus red local runs (or two shells on the same host disagreeing) evidence an environment difference, not a code defect. Match the symptom to the pin before rerunning anything:

| Symptom | Likely cause | Pin |
| ------- | ------------ | --- |
| `OSError: [Errno 95]` in ACL or security-check tests | `TMPDIR` filesystem has no xattr support | `export TMPDIR=/tmp` |
| Mode 0775 where the test expects 0755; permission checks fail on created trees | Login default `umask 0002` | `umask 022` |
| Suite green through a one-shot opener, red (or counts skew) in direct runs | The opener resolves a different `PATH`/dependency source | Export the repo env `PATH` explicitly, rerun both contexts identically |
| Commit aborts inside a hook with a tool-resolution or `FileNotFoundError` | Spawned shells do not inherit activation | Prefix hook commands: `PATH="$PWD/.venv/bin:$PATH" git commit ...` |
| One checkout green, a sibling checkout red at the same commit | Each checkout has its own environment, and the newer one used a different base interpreter | Compare the resolved base interpreter and its mode in both checkouts |
| Mode check rejects a checked-in file; `git status` is clean | Checkout created under `umask 0002`; git ignores read/write-bit drift | Compare index and disk modes, then normalize to the index modes |
| An exact event count is off by one; the log names a temp-path fallback | The temp root plus its fixed suffix exceeds the platform socket-path bound | Use a shorter temp root; measure the complete path |

### When the gate is the suite and no pin reaches it

`umask`, `TMPDIR`, and `PATH` fix **created** trees and **resolved** binaries. Six cases survive every pin. Recognize them and stop searching the pin list.

**1. The inspected file already exists and is group-writable.** A permission guard that checks a pre-existing executable does not care how new files are created. Probe the target itself:

```bash
stat -c '%a %n' "$(readlink -f "$(command -v python3)")"
# 775 <path>   -> no umask change reaches this. The mode already exists on disk.
```

If the suite passes `sys.executable` or another host-owned path into the guard, the only repairs are host-side (`chmod g-w` on that file) or test-side (make the seam explicit: pin a trusted path, or skip with an explicit reason). Do not weaken the guard.

**2. The guard runs inside a required gate.** When a pre-commit hook executes the suite, the hook is the gate. A gate that cannot pass on this host blocks every commit, for every change, including the change that would fix it. Diagnose it once:

```bash
umask 022                       # does the lock-file class clear?
git -c core.hooksPath=/dev/null commit --dry-run   # NO. never use this to land a commit
```

Read the last hook output, name the branch above, and stop. Do not re-run the gate hoping for a different result: each attempt is one full suite, and none can pass.

**3. The change that repairs the gate is blocked by the gate.** This looks impossible and is not. A pre-commit hook runs against the **working tree**, not against `HEAD`. So once the repair is staged, the hook sees the repaired code and the commit succeeds even while `HEAD` is still red. Stage the repair and commit it. If the repair is a test-only change, it still unblocks itself the same way.

**4. The checkout itself no longer matches the index-recorded modes.** A worktree or clone created under a permissive creation `umask` (`0002`) lands every tracked file group-writable (`0775`/`0664`) while the object database records `0755`/`0644`. A gate that maps reviewed programs or fixtures by exact mode then fails on many paths at once. `git status` compares only the executable bit, so read/write-bit drift against `100644`/`100755` leaves `git status` and `git ls-files -m` empty. A clean status is not proof that the modes agree. A session harness can create the checkout before the session pin exists, so the pin alone cannot prevent this case. Count the drift with an explicit index-versus-disk comparison, normalize the tree to the recorded modes, and re-run the comparison to verify the repair. The repair touches the filesystem only:

```bash
# Count tracked paths whose disk mode differs from the index mode.
git ls-files -z -s | while IFS= read -r -d '' e; do
  m=${e%% *}; p=${e#*$'\t'}
  case $m in 100644) w=644;; 100755) w=755;; *) continue;; esac
  [ "$(stat -c %a "$p")" = "$w" ] || echo "$p"
done | wc -l

git ls-files -s | awk '$1=="100755"{print $4}' | while IFS= read -r f; do chmod 0755 "$f"; done
git ls-files -s | awk '$1=="100644"{print $4}' | while IFS= read -r f; do chmod 0644 "$f"; done
```

Recreating the worktree under `umask 022` also produces the recorded modes. Do not commit the drifted modes and do not weaken a reviewed-mode map.

**5. A trust guard walks the `TMPDIR` ancestors, and the pinned location itself fails.** Some guards check every directory above a deployment root or a pytest `tmp_path` family for shared-write bits, not only the leaf. No `umask` reaches these directories: they already exist. Both common `TMPDIR` choices can carry shared-write bits on a shared host: a per-user directory that a session harness populates (measured `1775`) and a world-writable `/tmp` (`1777` on many hosts). `chmod` on a shared ancestor is also unsafe when concurrent sessions use the same directory. The repair is a dedicated owner-only root with a verified chain:

```bash
install -d -m 0700 "$HOME/<tmp-root>"
export TMPDIR="$HOME/<tmp-root>"
p="$TMPDIR"; while [ "$p" != / ]; do stat -c '%a %U %n' "$p"; p="$(dirname "$p")"; done
# accept the root only when every line is owner-owned and has no group/other write bit
```

The refusal message names an ancestor (for example `deployment root ancestor has unsafe shared-write bits`), survives a correct session `umask`, and reappears in every session that inherits the same `TMPDIR`. `pytest` derives `tmp_path` from `TMPDIR`, so one relocated variable heals every fixture tree. Verify the location the runner resolves (`tempfile.gettempdir()`) rather than assuming a default.

Never weaken the guard to get past the gate. The gate failing on a correct guard is the signal to fix the seam, not to remove the check.

**6. Two temp-root limits conflict on a deep `HOME`.** A guard that walks the temp ancestors needs an owner-only root. A module that derives a Unix-domain socket path needs a short root: the absolute temp root plus the longest fixed suffix must fit the platform path limit (about 100 bytes). A root below a deep `HOME` can be owner-only and still too long. When the path exceeds the bound, the code can record a fallback to the platform temp directory and continue. The log then carries one extra fallback entry, and tests that assert exact event or drift counts fail by one without naming `TMPDIR`. Select the root by failure class: use the short root (for example `/tmp`) for a module whose guards do not walk the temp ancestors, and keep the owner-only root for a module that does. One pin cannot cover both classes at once. Shorten the root to remove the extra entry; do not change the expected counts.

Then hold the pin constant. Every validation command in the session runs under the same `umask`/`TMPDIR`/`PATH`, and the PR body records the pin so the evidence is reproducible.

Establish the baseline before attribution. Run the same test subset under the same pinned environment on a detached scratch worktree at clean `origin/main`, and count pre-existing failures. Only the delta over that count belongs to the change; repair the delta, never the phantom set. Use a scratch worktree for this — in a multi-session repository the `stash` namespace is repo-global across worktrees, so a stash hop can apply a concurrent session's content to your tree.

Define completion by the delta: green branch runs under the pin, baseline count reproduced and quoted, and hosted checks observed. See [notes](testing-shared-host-env-pinning-and-baseline.notes.md) for the measured counts and probe details.

### When two checkouts disagree, compare environment identity first

A test result from one checkout is not evidence about another checkout of the same repository. This rule holds when both checkouts have the same commit, the same host, and the same time.

A tool that builds a virtual environment for a new worktree takes the first interpreter that it finds. That interpreter is often not the one that the existing environment uses. The two checkouts then run different binaries with different permissions. A guard that checks the interpreter reaches opposite verdicts in the two checkouts.

Compare the base interpreter in each checkout before you name the code, test order, or a fixture as the cause. Resolve the link before you compare. A guard inspects the target, not the link.

```bash
for v in <checkout-a>/.venv <checkout-b>/.venv; do
  printf '%s ' "$v"; stat -c '%a' "$(readlink -f "$v/bin/python3")"
done
# 755 <checkout-a>/.venv   -> private base; the trust guard accepts it
# 775 <checkout-b>/.venv   -> group-writable base; the trust guard rejects it
```

An equal commit and an equal host with different verdicts mean that the environments differ. Test order is not the cause.

Build the divergent environment against the interpreter that the trusted checkout uses:

```bash
uv sync --python <path-to-a-private-mode-interpreter>
```

Run both checkouts again. A difference that disappears was environmental. Only a failure that survives an equal environment identity belongs to the change.

Do not weaken a guard to correct this. The guard is right. The environment that it inspected was not the one you assumed.

### Batch Validation Across Candidate Changes

Use this branch when more than one candidate branch needs local evidence. The pin and the clean baseline are still required. The unit of comparison is the failing node-ID set, not the failure count.

1. Bind each candidate to its head SHA. Use the same profile, runner, and selection for the baseline and every candidate.
2. Build one clean baseline at the default-branch SHA under the pin. Use a complete disposable clone, not a partial clone and not a worktree with a `.git` file. Checkout and secret-scan tests can fail on those constructions.
3. Run the baseline and each candidate with the same clone, owner-only temp root, umask, and runner arguments. Write a JUnit report or a sorted failing node-ID list for each run.
4. Compare sets. `candidate_only = candidate_ids - baseline_ids`; `baseline_only = baseline_ids - candidate_ids`. A count delta hides swapped failures. Only the set delta attributes a failure to a candidate.
5. If two or more unrelated candidates have the same failing set, treat the set as a shared harness or host cause until evidence proves otherwise. Do not repair that set in each candidate.
6. Make the temp root short as well as owner-only. A guard can bound the complete Unix-socket path, not only the mode of the root. Measure the longest path that the suite creates and keep the absolute root within the remaining budget. A 7- or 8-character root can be necessary.
7. Use a fresh temp root for each run. Reused roots retain scratch directories and drift logs that create duplicate or false failures. A clean root is part of the pin.
8. If one process reaches the runner's hard session limit, split the same profile into shards. Require each shard to select a disjoint subset and the union to equal the full collection. A shard that times out is not coverage. Do not report a partial profile as a pass.
9. Fix only `candidate_only` failures in the candidate. If a `baseline_only` or common failure is a real repository defect, fix it on the default branch once. Document host-only failures with their evidence; do not weaken a guard to clear them.
10. Re-run the changed candidate under the same pin. The completion condition is an empty `candidate_only` set, not zero total failures.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Treat all local failures as change-caused | Ran the suite under the default login environment and started attribution | Mode/ACL and xattr failures were environment-only; none traced to the change | Pin the environment and count a clean-HEAD baseline before any attribution |
| Trust a green one-shot opener over red direct runs | One context used `uv run`-style opening, the other direct execution | The two contexts resolved different `PATH`/dependency sources; collected-set sizes also differed | Align the execution context before believing any green/red split |
| Baseline with a different `PATH` than the branch run | Comparison produced false "regression" counts from environment skew | Use byte-identical environment for baseline and branch runs |
| `git stash` hop for a dirty-tree baseline | A stash push/pop in a multi-session repository | The stash namespace is repo-global across worktrees; a pop applied a concurrent session's stash | Use a detached scratch worktree at verified `origin/main` instead |
| Re-run a structurally failing commit gate hoping it passes | Ran the hook three times after its failures were already attributed to host permissions | Every attempt costs a full suite run and none can pass. The repetitions also raised host load, so each attempt took far longer than the first | Diagnose the gate once, name the branch, and stop. Report the block instead of retrying it |
| Overlap your own full-suite runs while a gate is slow | Several independent suites launched together after the first hook attempt was slow | Host load reached roughly half the core count. Each later attempt inherited the contention, and the two concurrent writers made attribution noisy | Bound concurrent suites. One gate attempt at a time, and one validation owner per worktree |
| Escalate a host-environment failure before checking the existing rule | Filed a tracking issue for a mode-mismatch failure class | The pin set in this entry already names the cause and the fix. The issue restated a known rule | Search the existing rule before escalating. Extend it when the new case is not covered; do not duplicate it |
| Name test order as the cause of a difference between two checkouts | Bisected the order, and every step reproduced the failure, so the split looked like shared state | Both halves of the bisect ran in the same environment. The isolation run that passed ran in the other checkout | Compare the environment identity of both checkouts before you name order, pollution, or a fixture |
| Fix an ancestor shared-write refusal with `umask` or `chmod` | Pinned `umask 022`, then considered `chmod` on the flagged ancestor | `umask` shapes only created descendants; the ancestors pre-exist, and `chmod` mutates a directory that concurrent sessions share | Relocate `TMPDIR` to a dedicated `0700` root and `stat`-verify every ancestor before the run |
| Attribute an identical failure set to each candidate | Ran several unrelated heads and compared only failure counts | Every head produced the same non-passing set; the shared cause was the harness, not the changes | Compare node-ID sets to a clean baseline before attribution |
| Make the temp root mode-correct but long | Used an owner-only root with a long absolute path | A socket-path guard still refused the path; the fixed suffix left only a few bytes of the budget | Measure the complete path, not only the mode |
| Read a clean `git status` as proof that disk modes match the index | Checked `git status` and `git ls-files -m` after a mode guard rejected a checked-in file | Both commands ignore read/write-bit drift; 1,443 tracked paths differed from the index while both were empty | Compare index and disk modes with an explicit probe, then re-run the probe after normalization |
| Use an owner-only temp root under a deep `HOME` for a socket-path module | The owner-only root plus the fixed suffix exceeded the path bound | The code logged one extra fallback event and exact-count assertions failed by one | When `HOME` leaves no short owner-only root, select the temp root per failing class; keep the expected counts unchanged |
| Run the full profile in one process | Started the complete profile and waited for the session limit | The runner stopped after most, but not all, tests, so the remaining tests had no result | Split the profile into disjoint shards and prove the union |
| Use a worktree `.git` file or a partial clone | Ran checkout and secret-scan tests in a linked worktree or partial clone | Checkout tests and the secret-scan setup failed on the checkout construction, not the code | Use a complete disposable clone for the batch |

## Results & Parameters

### Configuration

```bash
umask 022
export TMPDIR=/tmp
export PATH="$PWD/.venv/bin:$PATH"   # substitute the repository's own tool environment
```

### Batch Comparison

```bash
# One sorted node-ID file per run.
comm -13 baseline-ids.txt candidate-ids.txt   # candidate-only failures
comm -12 baseline-ids.txt candidate-ids.txt   # common failures
```

- `shared_set_signal`: the candidate set equals the baseline set on two or more unrelated candidates. Classify it as shared harness or host state until evidence proves otherwise.
- `temp_path_budget`: the absolute temp root plus the longest fixed path suffix must fit the guard's limit.
- `temp_path_conflict`: an owner-only root and a short root can require different locations when `HOME` is deep. Pick per failing class; a module with no temp-ancestor guard takes the short root.
- `shard_coverage`: the union of the shard selections equals the full collection, and the sum of the selections equals the full count.
- `completion`: `candidate_only` is empty.

### Expected Output

- Phantom mode/ACL failures vanish; the local count drops to the clean-HEAD baseline count, and the branch count matches it (or improves by the intended fix delta).
- Green/red splits between one-shot openers and direct runs disappear once `PATH` is aligned.
- Hooks resolve repository binaries when invoked with the env `PATH` prefix.
- PR evidence (commands and counts) is reproducible under the documented pin.
- A structurally blocked gate is reported once with its measured cause, not retried.
- A repair that unblocks its own gate commits cleanly, because the hook sees the working tree.
- A mode check on checked-in files passes after the explicit index-versus-disk normalization, even when `git status` was clean before and after.
- An exact event count is restored by a shorter temp root, with no change to the expected count.
- A difference between two checkouts disappears after both checkouts use an equal environment identity.
- Ancestor shared-write refusals clear after `TMPDIR` moves to a verified owner-only root, with no mutation of shared directories. A module with no temp-ancestor guard takes a short root instead when a deep `HOME` leaves no short owner-only root.
- A clean baseline set and a candidate set exist for each head, and the `candidate_only` set is empty.
- Unrelated candidates that share a failing set are classified as a shared harness or host cause, not repaired separately.
- A split profile reports a shard union equal to the full collection.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A shared HPC host | Implementation validation on a shared HPC host, 2026-10-08/09 | 15 pre-existing failures under the login environment; 59/59 and 61/61 green under the pin; two independent parallel sessions reproduced the same phantom set and same recovery. See [notes](testing-shared-host-env-pinning-and-baseline.notes.md). |
| A shared networked-filesystem host | Release-candidate interface pytest on a shared host with a networked filesystem, 2026-10-27 | Ambient `TMPDIR` resolved under a per-user `1775` directory; ancestor trust guards refused two deployment-staging tests. Relocation to a `0700` root under `HOME` healed both; the same session re-confirmed the umask pin against document-identity guards. See [notes](testing-shared-host-env-pinning-and-baseline.notes.md). |
| A multi-candidate validation batch | Batch local validation with hosted CI unavailable, 2026-11-28 | Three unrelated candidates produced the same 156 non-passing outcomes; after a complete clone, a short owner-only root, and umask 022, the set fell to 7 host failures and each candidate had zero candidate-only failures. A single-process profile hit the session limit; two shards covered 21,083 of 21,083 tests. See [notes](testing-shared-host-env-pinning-and-baseline.notes.md). |
| A shared networked-filesystem host | Shared-host validation under umask `0002` and `0077`, 2026-12-29 | A permissive-umask checkout had 1,443 tracked paths with disk mode group-writable against the index; `git status` was clean. An owner-only root below a deep `HOME` exceeded the socket-path bound and added one fallback event. After normalization and a short root, both modules passed under both masks. See [notes](testing-shared-host-env-pinning-and-baseline.notes.md). |

## References

- [Hephaestus loop on an unconfigured host](hephaestus-loop-unconfigured-host-operation.md) — adjacent host bring-up runbook for the same class of unmanaged cluster machines.
- [Recover stashed work after a concurrent branch reset](tooling-git-recover-stashed-work-after-concurrent-branch-reset.md) — companion shared-checkout stash guidance (recovery direction).
- [Stage only your own files in a shared worktree](tooling-stage-only-your-own-files-in-shared-worktree.md) — companion shared-worktree discipline (staging direction).
- [Prove that parallel test shards partition the collected set](ci-shard-partition-proof.md) — coverage proof for a split full profile.
- [Ambient partial-clone lazy-fetch read hazard](ambient-partial-clone-lazy-fetch-read-hazard.md) — why a complete disposable clone is safer for read-heavy validation.
