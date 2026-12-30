---
name: code-quality-bot-ignores-noqa
license: BSD-3-Clause
description: "Triage GitHub code-quality findings and suggested patches against runtime behavior. Use for re-export shims, lazy exports, Protocol stubs, post-pytest.raises unreachable alerts, and unresolved review threads."
category: tooling
date: 2026-07-30
version: "1.4.0"
user-invocable: false
verification: verified-ci
tags: [github, pull-request, code-quality, review-threads, noqa, automated-suggestions, F821, E501, full-repo-lint, behavior-preservation, pytest, reachability, static-analysis]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/code-quality-bot-ignores-noqa.history"
history-cleanup-date: "2026-09-20"
---

# Triage github-code-quality Bot Findings and Suggested Patches

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-05-27; amended 2026-12-30 |
| **Objective** | Triage GitHub Code Quality findings and proposed patches independently, preserve intentional runtime behavior, validate accepted suggestions, and unblock PRs held by unresolved bot threads |
| **Outcome** | Resolved 10 false-positive bot threads across two PRs, established executable oracles for mixed real/false-positive findings, added a validation workflow after five suggestions made a green PR fail with six `F821` and two `E501` errors, and confirmed a post-`pytest.raises` assertion reachable with line coverage |
| **Verification** | verified-ci (ProjectHephaestus PRs #604 and #606 unblocked and merged; Inference360 PR #486 repaired at `2e26a71` with all exact-head checks green, 1,445 tests passed, and 85.22% coverage). The v1.2.0 PEP-562/PEP-544 triage material and the v1.4.0 post-`pytest.raises` reachability branch are verified-local. |

## When to Use

- `github-code-quality[bot]` (or similar static analyzer bot) posts a "Unused import" review comment on a deliberately-preserved import
- The import has an explicit `# noqa: F401` comment but the bot still flags it
- `gh pr view <N>` shows `mergeStateStatus: BLOCKED` even though `[.statusCheckRollup[] | select(.conclusion == "FAILURE")]` is empty
- Your repo's org-level branch protection (or rulesets) has `required_review_thread_resolution: true`
- An automated "unused import" suggestion removes a module alias that may still have executable consumers
- An "implicit string concatenation" suggestion is semantically harmless but makes the Python source exceed the configured line limit
- A code-quality or CodeQL check flags an assertion or cleanup statement after a `with pytest.raises(...)` block as unreachable
- You must decide whether to restructure a passing test or confirm a static-analyzer false positive with execution evidence
- Several automated suggestion commits land together and the previously-green PR begins failing `F821`, `E501`, or the repository's aggregate validation gate

**The "dynamic re-export" trigger (the most common cause).** This bites the `_impl_module`-style
pattern where a symbol is imported with `# noqa: F401` and is ONLY referenced via dynamic module
attribute access (`self._impl_module.NAME` or `module.NAME` lookups), never as a bare name in the
source. Ruff sees the `# noqa` and stays silent; the code-quality bot does NOT honor `# noqa` and
flags the line as "unused import."

**Why flagging looks inconsistent.** Sibling re-exports in the SAME file that follow the identical
pattern (e.g. `invoke_claude_with_session`, `current_trunk_githash`) are NOT flagged. The reason is
that the bot only comments on lines CHANGED in the current diff — so only a newly-added re-export
gets a comment, while pre-existing ones in unchanged lines are silently skipped. This explains the
seemingly-arbitrary subset of imports that get flagged.

## Verified Workflow

### Quick Reference

```bash
# 1. List all unresolved review threads with their IDs
gh api graphql -f query='
query {
  repository(owner: "ORG", name: "REPO") {
    pullRequest(number: <N>) {
      reviewThreads(first: 50) {
        nodes { id isResolved path line comments(first: 1) { nodes { author { login } } } }
      }
    }
  }
}' --jq '.data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved == false) | "\(.id) \(.path):\(.line) by \(.comments.nodes[0].author.login)"'

# 2. Post a single top-level explanatory comment
gh pr comment <N> --body-file /tmp/explanation.md

# 3. Resolve every thread you intend to dismiss
for TID in PRRT_AAA PRRT_BBB PRRT_CCC; do
  gh api graphql -f query='
    mutation Resolve($tid: ID!) {
      resolveReviewThread(input: {threadId: $tid}) {
        thread { id isResolved }
      }
    }' -f tid="$TID" --jq '.data.resolveReviewThread.thread'
done
```

### Validate an automated suggested patch before accepting it

A correct finding does not imply that the bot's proposed patch is correct. Treat every suggested
patch as untrusted code, including apparently mechanical import and string-style edits.

```bash
# Before deleting or renaming a symbol, enumerate every consumer in the complete file or tree.
rg -n '\b<symbol-or-alias>\b' <source-and-test-roots>

# After one suggestion or a tightly-related batch, inspect the range and run both Ruff modes.
git log --oneline <last-green-sha>..HEAD
git diff <last-green-sha>..HEAD
uv run ruff check <source-root> <test-root>
uv run ruff format --check <source-root> <test-root>

# Exercise affected behavior, then run the repository's complete required gate.
uv run pytest -q <affected-test-paths>
<repository-validation-command>
```

Apply these rules:

1. Before deleting an import alias, classify every search hit. If executable references remain,
   reject the deletion or migrate every consumer in the same validated change. `F821` is the direct
   lint oracle for a removed-but-still-used alias.
2. Explicit `+` does not exempt a source line from `E501`; indentation and the operator count toward
   the configured limit. Split literal content at a stable boundary while preserving the rendered
   value:

   ```python
   (
       "profile cleanup refuses a "
       + "non-owner-only directory"
   )
   ```

   Do not insert a runtime newline merely to shorten Python source. Exercise the generated
   script/string behavior after the split.
3. Run both `ruff check` and `ruff format --check`. A formatter pass is not a lint pass: formatting
   can be clean while `F821`, `E501`, or other semantic defects remain.
4. Run the full repository gate after the combined suggestion batch. A set of individually
   plausible edits can still be integration-red. If it fails, retain the valid suggestions and
   repair or revert only the defective patches.

### Reply-then-resolve recipe (single thread)

When you want to leave an in-thread explanation before resolving (instead of a top-level comment),
use this exact sequence. NOTE: `gh pr view <N> --json reviewThreads` does NOT work
(`Unknown JSON field: "reviewThreads"`); you MUST enumerate threads via GraphQL.

```bash
# a. Find the unresolved thread id (and the bot comment that opened it)
gh api graphql -f query='{repository(owner:"O",name:"R"){pullRequest(number:N){reviewThreads(first:50){nodes{id isResolved comments(first:1){nodes{author{login} body}}}}}}}' \
  --jq '.data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved==false)'

# b. Reply in the thread with the explanation
gh api graphql -f query='mutation($tid:ID!,$body:String!){addPullRequestReviewThreadReply(input:{pullRequestReviewThreadId:$tid, body:$body}){clientMutationId}}' \
  -f tid="<PRRT_...>" -f body="<explanation>"

# c. Resolve the thread
gh api graphql -f query='mutation($tid:ID!){resolveReviewThread(input:{threadId:$tid}){thread{isResolved}}}' \
  -f tid="<PRRT_...>"
```

### Detailed Steps

**Why the bot doesn't honor `# noqa: F401`.** The `github-code-quality[bot]` (and similar GitHub-Marketplace static analyzers) runs its own AST-based unused-import detection. It is NOT a wrapper around ruff/flake8/pyflakes, so it doesn't read those tools' suppression directives. The same is true for many CodeQL configurations: their queries don't honor `# noqa`.

**Why this matters.** GitHub branch protection / org rulesets can enforce `required_review_thread_resolution: true`. When enabled, ANY unresolved review thread (regardless of who wrote it or whether the review is `APPROVED` / `CHANGES_REQUESTED` / `COMMENTED`) blocks the merge. A bot leaving 7 unresolved threads on a PR means 7 blocks, even if every CI check is green and the bot's review state is merely `COMMENTED`.

**Why you should NOT just remove the imports.** Test-patch-seam re-exports preserve the existing test-mock surface after a refactor. Example: when extracting `BaseReviewer.__init__` from `PRReviewer` / `AddressReviewer`, the base class does:

```python
def _resolve_from_subclass_module(cls: type, name: str):
    module = importlib.import_module(cls.__module__)
    return getattr(module, name)
```

This means `BaseReviewer.__init__` reads `WorktreeManager` from `pr_reviewer`'s OWN namespace — so existing tests doing `patch("hephaestus.automation.pr_reviewer.WorktreeManager", ...)` still intercept. Removing the import per the bot's suggestion breaks `getattr(module, "WorktreeManager")` → `AttributeError`, breaking ~24 existing tests immediately.

**The correct resolution.** Resolve the threads with one explanatory PR comment that:
1. Names the design intent (test-patch seam) and where it's implemented (e.g. `_resolve_from_subclass_module`).
2. Names the alternative (removing imports) and why it breaks (`AttributeError` + test count).
3. Cites the `# noqa: F401` markers as documentation, not enforcement.
4. States that you're resolving all N threads as won't-fix.

Then use the GraphQL `resolveReviewThread` mutation for each thread. The REST `pulls/<N>/comments/<id>` endpoint's `resolved` field is READ-ONLY; the GraphQL mutation is the only way.

**Order of operations.**

1. Get thread IDs via the GraphQL query above. Each `id` looks like `PRRT_kwDOQww0as6E95j8` (base64-encoded).
2. Post the explanatory comment FIRST so reviewers see the rationale alongside the resolved threads.
3. Run the `resolveReviewThread` mutation for each ID.
4. `gh pr view <N> --json mergeStateStatus` should flip from `BLOCKED` → `UNKNOWN` → `CLEAN` over ~30s as GitHub re-computes mergeability.
5. If auto-merge was already armed (`gh pr merge --auto --squash`), it fires automatically once `CLEAN`.

### Triaging bot findings: false-positive vs genuine

**The bot does static, diff-scoped analysis that does NOT understand PEP 562 lazy exports,
PEP 544 Protocol stubs, or runtime reachability after a caught exception.** The resolve-via-GraphQL
remedy applies ONLY to confirmed false positives. Every bot thread must be triaged individually —
some findings are REAL and must be fixed in code. Do not blanket-resolve. Below are the finding
shapes observed in practice.

**Shape 1 — `__all__` export "not defined" on PEP-562 lazy-export packages (CAN BE REAL — must triage).**
The package `__init__.py` declares `__all__ = ["PipelineConfig", "run_pipeline", ...]` but defines
those names lazily via a module-level `def __getattr__(name)` (PEP 562 lazy import, per ADR-0002),
so the names are NOT statically bound at the module top level. The bot flags:
`The name 'PipelineConfig' is exported by __all__ but is not defined.`

Triage rule:

- If the name is genuinely resolvable via `__getattr__` (the lazy-export contract) → **FALSE
  POSITIVE**. Refute in the thread (cite PEP 562 module `__getattr__` + the ADR) and resolve via
  GraphQL. No code change.
- If the name in `__all__` has NO backing (a typo, or a symbol that was renamed/removed) → **REAL
  BUG**. `from pkg import ThatName` raises `ImportError` at runtime, and `__all__` is a lie. Fix by
  correcting `__all__` or adding the missing lazy branch. On #1851 these were real gaps — the lazy
  `__getattr__` branch did not yet cover two of the listed names → fixed by wiring them.

**Acceptance oracle (the robust check).** A static grep is NOT enough — it cannot see the lazy
path. Exercise every exported name through the actual attribute-access machinery:

```bash
# Must succeed for EVERY name in __all__ — exercises the lazy __getattr__ path.
python -c "import pkg; [getattr(pkg, n) for n in pkg.__all__]"
```

If this raises `AttributeError` / `ImportError` for a name, that name's finding is a REAL bug, not
a false positive.

**Shape 2 — Protocol `...` bodies flagged "Statement has no effect" (ALWAYS FALSE POSITIVE).**
On `stages/base.py`, `typing.Protocol` methods with `...` (Ellipsis) bodies are flagged
`This statement has no effect.` This is the PEP 544 canonical interface-marker idiom — the body
never executes under structural typing. It is ALWAYS a false positive: refute (cross-reference the
sibling skill `python-protocol-stub-ellipsis-not-pass`) and resolve. Do NOT "fix" it by switching
to `pass` — that trades one bot nitpick for another and violates the in-repo `...` convention.

**Shape 3 — duplicate-assignment finding (GENUINE — contrast case).** The bot flagged
`This assignment to 'exit_code' is unnecessary as it is redefined before use` — a REAL dead store,
fixed by deleting the first assignment. This reinforces the discipline: not every bot thread is a
false positive; triage each on its merits.

**Shape 4 — a statement after `with pytest.raises(...)` flagged "Unreachable code" (TRIAGE WITH EXECUTION EVIDENCE).**
A static analyzer can flag an assertion or cleanup statement after a `pytest.raises` context as
unreachable. Do not rewrite a passing test from the analyzer report alone. Test whether the flagged
statement executes.

Triage rule:

- Run the exact focused test node. Then measure line coverage for the test file and inspect the
  flagged line.
- If the test passes and the coverage report lists the flagged line in executed lines, the finding
  is a false positive. Reply in the thread with the exact node result and the line-level evidence,
  then resolve the thread. Keep the code unchanged.
- If the flagged line is missing from executed lines or the test fails, the finding is real. Repair
  the test so the line executes, then rerun the exact test and line-level check.
- A passing test does not prove that the assertion ran. A coverage report that has no data for the
  test file also does not prove that the line did not run. Correct the coverage scope first.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Add `# noqa: F401` to silence the bot | Annotate the import line so ruff doesn't flag it | The bot isn't ruff. It runs its own AST analysis and ignores comment-based suppressions. | Don't conflate ruff's noqa with arbitrary bots. Each bot has its own rule engine. |
| Add `__all__ = [...]` listing the re-exports | Make the public API explicit so the bot sees the import as "used" | github-code-quality's "unused import" check tracks symbol usage WITHIN the module, not export visibility. `__all__` does not suppress it. | `__all__` documents intent for humans + `from x import *`, but doesn't change AST-level usage analysis. |
| Remove the imports as the bot suggests | Take the bot's "best fix" recommendation literally | Breaks 24+ tests that use `patch("hephaestus.automation.X.Y", ...)` where Y is the now-removed re-export. The `getattr(module, "Y")` in the BaseReviewer pattern raises `AttributeError`. | Bots that statically analyze don't know about runtime `getattr` lookups. Reject suggestions that break runtime behavior to satisfy static rules. |
| Reply to each bot comment individually with a regular `gh pr comment` | Hope GitHub auto-resolves threads on follow-up | A reply is just another comment in the thread. Threads only resolve via the explicit `resolveReviewThread` mutation. | Resolving a thread is a state mutation; commenting in a thread is not. |
| Force-push to dismiss the bot's review | Hope the bot reposts on the new SHA and the old threads get auto-resolved | Threads pinned to specific lines persist across force-pushes if the lines still exist. New review run posts NEW threads on top of the old unresolved ones. | Force-push doesn't resolve threads. It can multiply them. |
| `gh pr view <N> --json reviewThreads` to enumerate threads | Pull the review-thread IDs via the convenient `gh pr view --json` interface | `gh` rejects it with `Unknown JSON field: "reviewThreads"` — review threads are not exposed on the REST-backed `gh pr view` JSON fields. | Use the GraphQL `reviewThreads(first:50)` query to enumerate thread IDs; `gh pr view --json` cannot do it. |
| Blanket-resolve ALL bot threads as false positives | Treat every github-code-quality[bot] finding as a noqa-style false positive and resolve without reading | On PR #1851 two of the `__all__` names had NO lazy `__getattr__` backing → `from pkg import X` would `ImportError` at runtime; the `__all__` finding was REAL. | Triage each thread individually. The `__all__`-export-not-defined finding CAN be genuine; run `python -c "import pkg; [getattr(pkg,n) for n in pkg.__all__]"` as the oracle before deciding false-positive. |
| Accepted an "unused import" deletion from import shape alone | The removed module alias still had six executable references, so the combined PR head failed with six `F821` errors. | Search actual symbol references before deleting an import; migrate every consumer or preserve the alias. |
| Accepted explicit-concatenation suggestions as mechanical style fixes | Two rewritten expressions occupied 101 and 127 source columns under a 100-column Ruff limit, producing two `E501` errors. | Source indentation matters; split literal content with explicit `+` while preserving the rendered value. |
| Trusted a passing formatter after accepting suggestions | `ruff format --check` accepted the source while `ruff check` still reported all eight defects. | Run both formatting and lint checks over the complete changed source/test surface. |
| Applied five suggestions without restoring a green aggregate gate | The final five-commit suggestion batch reached CI with six `F821` and two `E501` errors. | Run the repository's complete gate after each suggestion or reviewed atomic batch. |
| Restructured a passing test after a post-`pytest.raises` "Unreachable code" alert | Started a `try`/`finally` edit before checking execution evidence | The exact test passed and line coverage showed the flagged assertion in executed lines. The edit was unnecessary and was removed. | Confirm reachability with exact-node and line-level evidence first; resolve a confirmed false positive with no code change. |
| Treated an empty coverage report as proof that a test assertion was unreachable | Used a repository coverage configuration that measured only package source | The report omitted the test file, so it gave no evidence for the flagged line | Make the coverage scope include the test file and check executed and missing lines. No data is a measurement gap. |

## Results & Parameters

### Automated-suggestion validation incident

Inference360 PR #486 was green at `67fa509`. Five GitHub Code Quality suggestion commits then
changed two files. The final suggestion head `8162226` failed the aggregate validation gate with:

- six `F821` errors after deleting a `manifest_v2` module alias that still had six direct consumers;
- two `E501` errors after explicit-concatenation rewrites produced 101- and 127-column source lines.

The repair at `2e26a71` restored the required alias and split the Python literal fragments without
changing the generated shell strings. Local `just validate` passed with 1,436 tests, 9 skips, and
85.20% coverage. Exact-head GitHub CI passed with 1,445 tests and 85.22% coverage; validate,
pre-commit, SCA, SAST, secret scanning, and CodeQL were all green.

This v1.3.0 addition is verified-ci for this one Inference360 incident. It has not yet been repeated
across repositories, and no dedicated automated-suggestion ingestion harness was added.

**Specific numbers (ProjectHephaestus 2026-05-27):**

- PR #604: 7 inline comments from `github-code-quality[bot]`, 6 unresolved threads.
- PR #606: 8 inline comments (2 bot runs), 4 unresolved threads.
- Resolved with: 1 explanatory PR comment per PR + GraphQL `resolveReviewThread` × {6, 4} = ~10 GraphQL calls total.
- Time elapsed: ~3 minutes.
- After resolution, mergeStateStatus on #606: `BLOCKED` → `CLEAN` within 8 seconds. PR #604 took ~30s (GitHub recompute lag, not a real difference).

**Template for the explanatory PR comment:**

```markdown
The `github-code-quality` bot flagged N imports as "unused" in `<file_paths>`. All N findings
are intentional and I'm resolving them as won't-fix.

These imports are **deliberate test-patch seams** introduced by <refactor_name>. The base class /
runner / parent module resolves these symbols from the SUBCLASS's module at instantiation time
(see `<file>::<function_name>`), which preserves N+ existing test mocks of the form:

    patch("<module_path>.<SymbolName>", ...)

Removing the imports per the bot's suggestion would break those tests immediately, since
`getattr(module, "<SymbolName>")` would raise `AttributeError`. The `# noqa: F401` markers +
inline comments document this; the bot doesn't honor `noqa` directives.

Resolving all N unresolved bot threads on this PR.
```

**Detection one-liner — is your blocked PR a victim of unresolved bot threads?**

```bash
# Returns the list of unresolved review threads. If the only authors are bots and your CI is green,
# this skill applies.
gh pr view <N> --json mergeStateStatus,statusCheckRollup,reviews --jq '{
  state: .mergeStateStatus,
  failingChecks: [.statusCheckRollup[] | select(.conclusion == "FAILURE") | .name],
  reviews: [.reviews[] | {state, author: .author.login}]
}'
```

If `state: BLOCKED` + `failingChecks: []` + all reviews are by bots → run the resolveReviewThread loop.

### Expected evidence for a post-`pytest.raises` reachability check

- Exact focused test output: `1 passed`.
- Coverage record: the test file is present, the flagged line is in executed lines, and no line in the
  flagged block is missing.
- Outcome: a false positive with no code change when both hold; repair and rerun when either fails.

## Related Skills

- `ci-failure-triage-and-diagnosis` — exact-log-first diagnosis and PR-versus-main failure
  classification.
- `ruff-specific-rule-fixes` — repository-wide Ruff checks, `E501` behavior, and rule-specific
  repair patterns.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| ProjectHephaestus | PR #604 (BaseReviewer dedupe refactor) | 7 bot comments on `pr_reviewer.py` + `address_review.py` flagging re-exports of WorktreeManager / StatusTracker / ThreadLogManager / get_repo_root. Resolved with one PR comment ([4555021222](https://github.com/HomericIntelligence/ProjectHephaestus/pull/604#issuecomment-4555021222)) + 6 GraphQL resolveReviewThread mutations. PR auto-merged. |
| ProjectHephaestus | PR #606 (IssueImplementer phase-runner split) | 8 bot comments on `implementer.py` flagging re-exports of invoke_claude_with_session / get_repo_slug / is_plan_review_approved / AGENT_IMPLEMENTER. Same resolution: 1 explanatory comment + 4 mutations (4 already resolved from first bot run). PR auto-merged. |
| ProjectHephaestus | PR #659 (find_pr_for_issue re-export) | A deliberate `from ._review_utils import find_pr_for_issue  # noqa: F401` re-export in `implementer.py` — added so tests can `patch("hephaestus.automation.implementer.find_pr_for_issue")` and the runtime call `self._impl_module.find_pr_for_issue(...)` resolves dynamically — was flagged "Import of 'find_pr_for_issue' is not used." PR showed `mergeStateStatus: BLOCKED`, `mergeable: MERGEABLE`, all CI green. Sibling re-exports (`invoke_claude_with_session`, `current_trunk_githash`) followed the identical pattern but were NOT flagged (only diff-changed lines get comments). Resolved 1 thread via `addPullRequestReviewThreadReply` (one explanatory reply) + `resolveReviewThread` → PR unblocked and MERGED within seconds. |
| ProjectHephaestus | PR #1851 (epic #1809 `hephaestus/automation/pipeline/` package) | Three new finding shapes on one PR, each triaged individually (verified-local). (1) **`__all__` "not defined" on a PEP-562 lazy-export package** — the `__init__.py` declared `__all__ = ["PipelineConfig", "run_pipeline", ...]` with names bound lazily via `def __getattr__(name)` (PEP 562, per ADR-0002). Two of the listed names had NO lazy backing → GENUINE bug (`from pkg import X` → `ImportError`); FIXED by wiring the missing `__getattr__` branches. Acceptance oracle: `python -c "import pkg; [getattr(pkg,n) for n in pkg.__all__]"`. (2) **Protocol `...` bodies flagged "Statement has no effect"** on `stages/base.py` — PEP 544 interface-marker idiom, ALWAYS a false positive; refuted (see sibling skill `python-protocol-stub-ellipsis-not-pass`) + resolved via GraphQL, no code change. (3) **duplicate `exit_code` assignment "unnecessary as it is redefined before use"** — GENUINE dead store; FIXED by deleting the first assignment. Lesson: triage every bot thread; the resolve-via-GraphQL remedy is for confirmed false positives only. |
| Inference360 | [PR #486](https://github.com/LLM360/Inference360/pull/486) (five automated suggestion commits) | The bot's import-removal patch left six live alias references (`F821`), and two explicit-concatenation patches exceeded the configured source limit (`E501`). The repair preserved the valid suggestions, restored the alias, split literal content without changing generated shell output, and passed all exact-head checks with 1,445 tests and 85.22% coverage. |
| A Python automation repository (name withheld) | Post-`pytest.raises` unreachable alert on a passing cleanup assertion | Exact focused node passed; line coverage listed the flagged assertion in executed lines with no missing lines in its block. The reply cited the exact node and line evidence, and the thread was resolved with no code change. |
