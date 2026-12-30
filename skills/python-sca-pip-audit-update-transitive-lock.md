---
name: python-sca-pip-audit-update-transitive-lock
license: BSD-3-Clause
description: "Remediate pip-audit findings with targeted transitive lockfile updates. Check artifact evidence, package-manager lock-format compatibility, and propagation to open or stacked pull requests before you claim a dependency scan is unblocked."
category: ci-cd
date: 2026-12-30
version: "1.3.0"
user-invocable: false
verification: verified-ci
tags:
  - github-actions
  - python-sca
  - security-dependency-scan
  - pip-audit
  - uv
  - uv-lock
  - pixi-lock
  - pixi-update
  - lockfile
  - lockfile-propagation
  - lock-format-v7
  - ci-pixi-version
  - stacked-pr
  - transitive-dependency
  - dependency-scanning
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/python-sca-pip-audit-update-transitive-lock.history"
history-cleanup-date: "2026-09-20"
---

# Python SCA Pip-Audit Transitive Lockfile Remediation

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-30 |
| **Objective** | Resolve required Python dependency-scan failures from a vulnerable transitive package without weakening or bypassing pip-audit. |
| **Outcome** | Update only the affected locked package, confirm the CI-equivalent audit, and identify whether the fix must propagate to an open or stacked pull request before that pull request can pass. |
| **Verification** | `verified-ci`: required dependency scans passed after targeted lockfile updates, and a stacked pull request stayed red while its base and merge result still contained the vulnerable pin. |

The same rule applies to `uv.lock` and `pixi.lock`: clear the vulnerability by updating the lock, not by weakening the scan. A fix on the default branch does not automatically reach a pull request whose base is another branch.

## When to Use

- A required pip-audit or Python SCA job fails with a summary such as `Found 1 known vulnerability in 1 package`.
- The failing log does not show the advisory or fixed version, or the report is an uploaded artifact.
- The vulnerable package is transitive and is not declared in the project manifest.
- A lock update changes only a transitive package or a constraint that permitted the old pin.
- A fixed default branch still leaves an open pull request red on the same dependency scan.
- A pull request is stacked on a feature branch, and a separate fix merged to the default branch does not change the stacked base or merge result.
- A package-manager version cannot read the lockfile format committed by the branch.
- Restricted local environments make the package manager or audit tool write to an unwritable cache.

## Verified Workflow

### Quick Reference

```bash
# 1. Read the failing job and its report artifact.
gh run view <run-id> --job <job-id> --log
gh run download <run-id> -n <report-artifact> -D <temporary-dir>

# 2. Reproduce the CI audit with writable caches.
UV_CACHE_DIR=<temporary-uv-cache> XDG_CACHE_HOME=<temporary-xdg-cache> \
  uv run --locked --extra dev python -m pip_audit \
  --local --format=json --output=<before-report.json>

# 3. Confirm whether the package is direct or transitive.
pip show <vulnerable-package> <parent-package>

# 4. Update only the vulnerable package in the lock.
uv lock --upgrade-package <vulnerable-package>
# Pixi equivalent:
pixi update <vuln-package>

# 5. Repeat the exact CI audit and inspect the lock diff.
UV_CACHE_DIR=<temporary-uv-cache> XDG_CACHE_HOME=<temporary-xdg-cache> \
  uv run --locked --extra dev python -m pip_audit \
  --local --format=json --output=<after-report.json>
git diff -- <lockfile>
```

### Detailed Steps

1. **Read the failing job and its artifact.** Use the exact failing job log. Read the uploaded JSON report when the log contains only a summary. Get the package, installed version, advisory, and fixed versions from that evidence.

2. **Reproduce with the CI command.** Match the workflow command. If the environment has a read-only home, redirect both `UV_CACHE_DIR` and `XDG_CACHE_HOME` to writable temporary paths. Use the project's locked invocation so the reproduction covers the committed dependency set.

3. **Trace the package before you edit a manifest.** Use installed package metadata or the lock graph. Distinguish a runtime dependency from a development-tool dependency. A transitive package normally needs a lock update, not a new direct project requirement.

4. **Prefer a targeted lock update when a fixed release exists.** Use `uv lock --upgrade-package <package>` for uv, or `pixi update <package>` for pixi. Do not run a broad resolver refresh when a targeted update is sufficient. Inspect the lock diff and confirm that only the intended package metadata changed.

5. **Handle the constraint branch before you regenerate.** If the manifest constraint already permits the fixed version, a plain lock re-solve can keep the old pin. Use the package manager's targeted update command. If the fix adds or raises an explicit constraint on the default branch, bring that constraint into the branch and re-solve. Confirm the lock still changes even after the constraint arrives.

6. **Repeat the CI-equivalent audit.** Expect no known vulnerabilities in the after-report and confirm the fixed package version in both the JSON report and the lockfile. Run other affected checks only when the lock change can affect them. Commit only files in scope.

7. **Require fresh green evidence.** Push the change and confirm the required dependency scan and lock-freshness checks on the updated pull request head. A local audit does not replace the required check. Never suppress a fixed vulnerability to make the gate pass.

8. **Propagate only as needed.** A default-branch dependency fix clears other open pull requests only when that fix is present in their base chain or updated head. For each blocked pull request, inspect `baseRefName`, `baseRefOid`, and `headRefOid`. Compare the locked package version in the default branch, the target base branch, and the target merge result or head.

   - **Default-branch base:** Bring the fixed default branch into the branch through the repository's allowed update path. Confirm that the lock contains the fixed package, then rerun the required scan.
   - **Stacked base:** The pull request base is another feature branch. A fix merged to the default branch does not change that base branch or the pull request merge result. Propagate the lock change through the stacked base chain, or bring it into the target head without flattening the stack into the default branch. Then run a new required scan on the updated head or merge result. Do not report the stacked pull request as unblocked before that scan is green.

9. **Check lockfile compatibility.** If the branch introduces a lockfile format that the CI-pinned package manager cannot read, bump the CI package-manager version to one that reads that format. Verify that the newer version can read an older lock on the default branch without rewriting it. Remove every obsolete pin in workflows and composite actions.

### Propagation Example

```bash
gh pr view <target-pr> --json baseRefName,baseRefOid,headRefOid,mergeable
gh api repos/<owner>/<repo>/contents/<lockfile>?ref=<target-head-or-merge-sha> \
  | base64 --decode | grep -n -A3 '<package-name>'
```

Use this check before a review or status report says that a dependency-fix pull request unblocks another pull request. A green default-branch scan proves only that the default branch is fixed. It does not prove that a stacked base or open pull request carries the fixed lock entry.

When a stacked pull request needs the default-branch fix, prefer updating its base chain so the stack keeps its own diff. Avoid rebasing the dependent directly onto the default branch unless that is the intended stack change. See `git-stacked-prs-rebase-merge-worktree-orchestration.md`.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Weaken or bypass SCA | Treated a pip-audit failure as noise or planned an inline suppression | A fixed release existed, so suppression hid a real and remediable finding | Keep the scan fail-closed when a fixed version exists and update the lock |
| Rely on the job summary only | Read only `Found 1 known vulnerability in 1 package` | The summary did not identify the package, advisory, or fixed version | Download and inspect the report artifact |
| Assume the package is direct | Searched manifests for the vulnerable package | The package was transitive through a development tool | Trace `Required-by` metadata before editing declarations |
| Use default cache paths in a restricted sandbox | Ran the audit with the host home cache | The audit tool failed with `Read-only file system` | Redirect `UV_CACHE_DIR` and `XDG_CACHE_HOME` to writable temporary paths |
| Run a broad dependency refresh | Updated the full resolver graph | Unrelated package churn increased review risk | Use a targeted update for the vulnerable package |
| Run plain `pixi lock` when the constraint already allowed the patch | Expected re-solve to select the fixed release | Locked resolution kept the old pin | Use `pixi update <package>` when the constraint already permits the fixed version |
| Rebase a sibling branch onto a fixed default branch without checking the lock | Expected the vulnerable pin to clear after a plain rebase | The re-solve did not change the lock unless the fix or constraint was present and the lock was updated | Inspect the lock at the updated base or head, regenerate when needed, and require a new scan |
| Report a default-branch dependency update as unblocking a stacked pull request | Compared only the fixed default-branch scan with the target's old red scan | The target used a feature branch as its base; the default-branch fix was absent from its base and merge result | Check `baseRefName`, the base lock, and the head or merge-result lock; propagate through the stack and rerun the required scan before claiming an unblock |
| Ship a newer lock format with an older CI package manager | Updated the lock locally and pushed it with the old CI pin | Every job failed while the package manager tried to read the newer format | Bump every CI pin to a compatible version and verify backward read safety on the default branch |

## Results & Parameters

### Lock Remediation

- **Authoritative package evidence:** the failing job artifact, installed metadata, and lock graph.
- **Minimal uv update:** `uv lock --upgrade-package <vulnerable-package>`.
- **Minimal pixi update:** `pixi update <vulnerable-package>`.
- **Expected audit result:** `No known vulnerabilities found`.
- **Expected lock diff:** only the vulnerable package version, source artifact metadata, or its explicit constraint changes.
- **Success evidence:** the required dependency scan passes on the updated pull request head, and the lock-freshness check also passes.

### Propagation Evidence

- **Check fields:** target `baseRefName`, `baseRefOid`, `headRefOid`, and the lock entry at the target base or merge result.
- **Default-branch result:** proves only that the default branch lock is fixed.
- **Stacked result:** requires the fix in the stacked base chain or the target head, followed by a fresh green required scan.
- **Unblock statement:** name whether the fix is already present or still needs propagation. Do not claim an unblock from another pull request's green scan alone.

### Lock Format Compatibility

- **Failure shape:** the CI package manager reports that the committed lock format is newer than its maximum supported version.
- **Fix:** raise every CI pin for that package manager to a compatible version.
- **Safety check:** the newer package manager reads an older lock in a dry or locked mode without rewriting it.
- **Coverage check:** inspect workflows, composite actions, and all other CI entry points for old version pins.

### Evidence Boundary

The rule applies when the required scan evaluates a transient lock inside the checked-out branch or merge result. A repository can use a different update path, check name, or package manager. Inspect the current base reference, workflow definition, and required status result before you claim that one pull request unblocks another.

## References

- [uv lock documentation](https://docs.astral.sh/uv/concepts/projects/sync/#updating-the-lockfile)
- [pip-audit documentation](https://pypa.github.io/pip-audit/)
- [Pixi update documentation](https://pixi.sh/latest/reference/cli/pixi/update/)
- [GitHub Actions events that trigger workflows](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows)
- `uv-lock-stale-after-constraint-regenerate-verify-marker.md` — regenerate and verify a stale lock after constraint or marker changes.
- `dependabot-lockfile-rebase-regenerate-resign.md` — lock regeneration and signing mechanics for automation pull requests.
- `git-stacked-prs-rebase-merge-worktree-orchestration.md` — update a stacked base chain without flattening the stack.
- `pip-audit-policy-file-over-inline-ignores.md` — keep approved exception policy explicit when no fixed release exists.
