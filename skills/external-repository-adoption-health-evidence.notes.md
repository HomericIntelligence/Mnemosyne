# Notes: external-repository-adoption-health-evidence

Supporting detail for [external-repository-adoption-health-evidence.md](./external-repository-adoption-health-evidence.md).

## Source case

A read-only comparison on 2026-12-16 examined two public repositories: a new
single-repository TypeScript agent framework and a multi-repository architecture
hub that references its components as submodules. The first metadata pass used
star counts, feature lists, test-file counts, and benchmark tables from the
READMEs. A second pass inspected fresh shallow clones, GitHub API metadata, the
latest CI run jobs, test configuration, release workflow triggers, open issues,
and ADR status markers. The second pass changed the recommendation from
replacing one with the other to running bounded pilots and treating the
repositories as different layers.

All organization, repository, person, and issue identifiers are withheld.
Counts are omitted or qualified because they identify the source repositories.

## Verified findings that changed the decision

- **Default-branch primary CI was red.** The latest run of the main workflow on
  the default branch failed its verify, documentation-example, and
  documentation-output jobs. Security scanning, repository hygiene, secret
  scanning, version policy, and container jobs passed in the same period.
  Passing auxiliary checks were not a green signal for the primary gate.
- **Many test files were excluded from public runs.** Per-package test configs
  listed quarantined files whose comments said they read material that the
  public repository leaves out on purpose. Tracking issues existed for each
  package. A raw test-file count overstated effective public coverage.
- **Release gating was incomplete.** An open issue reported that an earlier
  version published from a commit whose required CI had failed. The release
  workflow allowed publication without a green-commit guard at that time.
- **Benchmark claims had a clear provenance limit.** The claim record marked
  the headline figures as sealed internal evaluations that were not
  independently audited. Raw per-task artifacts were not committed and were
  available on request. Public CI reproduced only a keyless subset.
- **Implementation breadth was real but concentrated.** Core features had real
  modules and tests: durable runs, work queues, journals, checkpoints, leases,
  approvals, sandbox, memory backends, MCP registry, and an authenticated agent
  server. The source tree was very large, included source files over ten
  thousand lines each, and was authored by a small contributor group under a
  rapid release cadence.
- **The meta-repo components had long histories, but the target was not run.**
  Its submodules showed hundreds to thousands of commits each, with pins close
  to current heads. Most ADRs were still proposed, not accepted. The Fleet
  acceptance plan explicitly said real-worker acceptance had not run. The
  nightly reliability workflow failed on environment setup: a container health
  check failed and a package install hit the externally managed environment
  rule. Those failures were not proof of a core product regression.

## Decision branches that generalize

### Auxiliary checks are not the primary gate

A repository can show green security, hygiene, and policy checks while its main
verify workflow fails. List all jobs in the latest default-branch run of the
primary workflow and read the failed step names. Do not summarize "most checks
pass" as "CI is green".

### A test count is not a coverage statement

Search test configuration files for exclusion lists, quarantine markers, and
skip directives. Read the comments beside them. A large repository can hold
thousands of test files that cannot run in the public tree because their
fixtures are intentionally absent. Report effective tests, not file count.

### A release is not a gate proof

Inspect the release workflow triggers and the publish job dependencies. Confirm
that publishing requires the same gate as the protected branch, or that the
release target commit must have green required checks. Search open issues for
reports of publishes from red commits.

### Sealed internal results are hypotheses

A benchmark table can carry a status in its source-of-truth record. Read that
record before you quote a number. If the figures are internal or sealed, the
raw artifacts are not committed, and public CI runs a keyless subset, keep the
numbers out of the measured evidence column.

### Different layers are complements, not substitutes

A single-process agent framework and a meta-repo of services and submodules
solve different problems. Classify the layer from the tree and architecture
documents. Compare features only within the same layer. For the other layer,
state the integration boundary and the ownership of state, transport, and
identity.

### Proposed ADRs and unrun acceptance targets are not deployed behavior

Count ADR statuses before you read the architecture diagram as current state.
Find the explicit acceptance target and its run evidence. A meta-repo CI run
that validates configuration and its web surface does not prove the component
mesh works end to end.

## Verification evidence

- Evidence came from fresh shallow clones, GitHub metadata, CI run job lists,
  workflow files, test configuration comments, ADR status lines, and open issue
  text. No candidate code was executed and no candidate repository was changed.
- This skill describes a read-only evidence workflow; no new library tests are
  added for the skill text.

## Validation

From the delivery worktree at the resolved default-branch base:

- `uv run python scripts/validate_plugins.py` — valid: 1266/1266 skill files.
- `uv run python scripts/check_pii.py` — OK: no direct PII patterns found.
- `uv run python -m pytest tests/test_validate_plugins.py tests/test_schema_validation.py tests/test_check_pii.py -q` — 87 passed.

The main skill file is 11,478 bytes in this change. Do not put version history
in the main skill file.
