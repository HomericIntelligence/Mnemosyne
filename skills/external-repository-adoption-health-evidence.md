---
name: external-repository-adoption-health-evidence
description: "Verify an external repository's live health before adoption or comparison. Use when star counts, feature lists, test counts, or README benchmark claims drive the decision; check layer, default-branch CI, excluded tests, release gating, claim provenance, code shape, and component pins."
category: tooling
date: 2026-12-16
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [adoption, repository-evaluation, ci-health, quarantined-tests, release-gating, benchmark-claims, meta-repo, submodules, maintenance-risk]
---

# External Repository Adoption: Verify Live Health Evidence

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-16 |
| **Objective** | Decide whether an external repository is safe to adopt or compare from current, revision-bound evidence instead of headline counts and documentation claims. |
| **Outcome** | Operational. A code-level verification pass on two candidate repositories corrected initial metadata-based confidence: the primary default-branch CI was red while several auxiliary checks passed, test configuration excluded many test files that depend on intentionally omitted material, a release-path issue reported a publish from a red commit, benchmark claims were sealed internal with no committed artifacts, and a meta-repo left most ADRs proposed with an unrun acceptance target. The comparison changed to bounded pilots. |

Metadata describes a repository at one moment. It does not prove that the repository is healthy today. A young repository can show fast growth, many features, and thousands of test files while the primary CI job fails and excluded test suites do not run in public CI. A meta-repo can show a complete architecture diagram while most decisions remain proposed and the end-to-end target has not run.

## When to Use

- An adoption or comparison decision is driven by star counts, feature lists, test counts, release cadence, or README benchmark tables.
- You compare two external projects and have not confirmed that they operate at the same layer.
- A candidate repository is new, had a large recent code import, or releases frequently.
- A candidate uses submodules, ADRs, or an architecture hub, and you need current delivery status.
- A release, badge, or benchmark number is about to be recorded as evidence of quality.

## Verified Workflow

### Quick Reference

```text
1. Classify layer and role. Compare only equivalent layers.
2. Bind a fresh snapshot: full commit SHA, date, default branch, latest release.
3. Verify the latest primary CI run on the default branch: read every job.
4. Inspect test configs for excluded or quarantined files and their reasons.
5. Check release gating: can a release publish from a red commit?
6. Check claim provenance: audit status, raw artifacts, public CI reproduction scope.
7. Check code shape and maintenance risk: source/test size, largest files, contributors.
8. For a meta-repo: component activity, pin age, ADR statuses, unrun acceptance targets.
9. Run one bounded local proof and record the limits.
```

### Suggested Approach

1. **Classify the layer before you compare features.** A single-process framework or runtime, a meta-repo or architecture hub, a control-plane service, and a library are different layers. Read the stated purpose and inspect the layout. A repository whose tree is mostly documentation, configuration, and submodules is a hub; a repository with published runtime packages is a framework. Compare feature lists only between equivalent layers. When the layers differ, evaluate complementarity or integration.
2. **Bind the evidence to a fresh snapshot.** Record the full commit SHA, date, remote default branch, latest release tag, and repository age. Use a fresh clone or live API metadata. Do not mix facts from an old local checkout with current branch state. If remote access is unavailable, bind to the local SHA and report the unverified remote checks.
3. **Read the latest primary CI run on the default branch.** List the workflows, identify the main verify or test workflow, and view the latest run's complete job list. Read failed step names and logs. Passing security, hygiene, secret-scan, or version-policy checks do not make the primary workflow green. Separate product failures from environment or setup failures. Both deny a clean signal, but their risk differs.
4. **Inspect test exclusions, quarantine, and skip configuration.** Search test configs, workflows, and scripts for excluded or quarantined paths, skip markers, and comments that name omitted fixtures or internal material. Subtract excluded files before you report a test count. A large test count can include suites that never run in public CI.
5. **Check release gating.** Read release workflow triggers and the publish job's dependencies. Confirm that the publish job requires the same checks as the protected branch, or that its target commit must have green required checks. Search open issues for reports of releases from red commits. Check the latest release commit against required CI. A release is not proof of a gated green build.
6. **Check claim provenance.** Find the source-of-truth record for benchmark or capability numbers. Record whether figures are independently audited or sealed internal, whether raw artifacts are committed or available only on request, and what public CI actually reproduces. Treat unreproduced figures as hypotheses. Do not copy them into a decision table as measured facts.
7. **Inspect code shape and maintenance risk.** Measure non-test source lines against test lines, locate the largest source files, and check contributor concentration, commit age, release cadence, and open issue themes. Separate real implementation modules from generated files and documentation. Very large single-file modules and rapid API churn raise review and integration cost.
8. **For a meta-repo or hub, evaluate components separately.** List the submodules, compare pinned SHAs with current component heads, and inspect each component's commit history and recent activity. Count ADR statuses (accepted, proposed, superseded). Find the acceptance target and confirm whether it has run. A green meta-repo CI run proves its configuration and web surface, not the whole component mesh.
9. **Run one bounded local proof and record the limits.** On a temporary clone or checkout, validate one or two keyless claims: a documented quickstart command, a minimal test, or a resume and persistence path. Record the exact command, result, and remaining gaps. Recommend a pinned pilot instead of wholesale adoption when evidence is incomplete. Continue with the available local evidence when a check fails; state each unverified item.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Trusted stars, feature lists, and test counts as health proof | Used repository metadata and the number of test files to judge maturity. | The latest default-branch primary CI run was red, and test configs excluded many suites that read intentionally omitted material. | Read the primary CI run and test exclusion lists before you trust counts. |
| Treated passing auxiliary checks as a green CI signal | Observed passing security, hygiene, secret-scan, and version-policy runs. | The primary verify and documentation jobs failed on the same commit. | Read every job of the primary workflow for the reviewed commit. |
| Assumed a recent release proves gates passed | Saw a tagged release and treated it as a quality signal. | An open issue reported that a release published from a commit whose required CI had failed. | Inspect the release trigger, target revision, and publish gate. |
| Quoted README benchmark tables as comparable evidence | Compared headline percentages across harnesses and models. | The claim record marked figures sealed internal and not independently audited; raw artifacts were not committed, and public CI ran only a keyless subset. | Check claim provenance and reproduction scope before quoting numbers. |
| Compared a framework and a meta-repo feature by feature | Built a feature matrix from both READMEs. | The candidates were different layers: an in-process runtime and a hub of submodules. | Classify layer and compare only equivalent layers. |
| Treated proposed architecture as deployed behavior | Read the architecture diagram as current system state. | Most ADRs were proposed, and the end-to-end acceptance target had not run. | Count ADR statuses and find run evidence for each claimed path. |

## Results & Parameters

### Configuration

```yaml
snapshot:
  full_sha: required
  date: required
  default_branch: required
  latest_release: required
ci_evidence:
  primary_workflow: main verify or test workflow
  run: latest default-branch run
  all_job_conclusions: required
  failed_steps: record names and logs
test_evidence:
  excluded_or_quarantined_files: search test configs and workflows
  exclusion_reason: record why they do not run
  effective_test_count: subtract excluded files
release_evidence:
  publish_trigger: tag, dispatch, or merge
  required_ci_dependency: confirm gate
  red_commit_reports: search open issues
claim_evidence:
  audit_status: independent or internal
  raw_artifacts: committed or on request
  public_ci_scope: what CI reproduces
code_evidence:
  non_test_source_size: lines and package count
  largest_files: inspect for monolith risk
  contributor_concentration: authors and commit share
  release_cadence: recent tag frequency
meta_repo_evidence:
  components: submodule list and roles
  pin_age: pin date against component head
  component_activity: commit history per component
  adr_status_counts: accepted, proposed, superseded
  acceptance_target: run or unrun
decision:
  pinned_revision: full SHA or release tag
  bounded_pilot: one keyless proof
  recorded_limits: unverified checks
```

### Expected Output

- A layer classification and scope statement for each candidate.
- A revision-bound evidence table for CI, excluded tests, release gating, claim provenance, code shape, and meta-repo status.
- Explicit labels for sealed, internal, unverified, or not independently audited claims.
- A decision to reject, run a bounded pilot, or integrate at a named boundary, with exact revision and known gaps.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Public framework candidate | Read-only adoption comparison of a new single-repository framework | [notes.md](external-repository-adoption-health-evidence.notes.md) |
| Public meta-repo candidate | Read-only comparison of a multi-repository hub with submodules | [notes.md](external-repository-adoption-health-evidence.notes.md) |

## References

- [External orchestration tool adoption](external-orchestration-tool-adoption.md)
- [External benchmark configuration match for adoption](external-benchmark-config-match-adoption.md)
- [CI release gate stricter than the branch](ci-release-gate-stricter-than-branch-green-not-transferable.md)
- [CI release pipeline must mirror the required PR gate](ci-release-pipeline-must-mirror-required-pr-gate.md)
- [Documentation claim drift liveness and provenance gate](doc-claim-drift-liveness-and-provenance-gate.md)
- [README badges live sources and count drift prevention](readme-badges-live-sources-and-count-drift-prevention.md)
