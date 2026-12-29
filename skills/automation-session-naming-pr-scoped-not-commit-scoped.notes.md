# Supporting Evidence: Artifact-Stable Session IDs and Checkout-Scoped Transcript Lookup

Supporting evidence for [the main skill](./automation-session-naming-pr-scoped-not-commit-scoped.md). This companion is outside normal retrieval.

## Verification Record

- Verification date: 2026-12-29.
- Scope: focused session resolver tests and cross-caller resume tests.
- Result: 47 focused tests passed; 144 guard tests passed; Ruff reported no issues; mypy reported no issues in the two changed test files.
- Remote CI result: not recorded at authoring time.
- Privacy: project names, issue numbers, local paths, and branch identifiers are removed or generalized.

## Regression Scenarios Verified

- A root transcript resolves after its recorded worktree is removed and replaced.
- A root transcript resolves from a replacement worktree.
- A recreated worktree at the same path resolves its own transcript.
- A sibling worktree resolves the main checkout transcript.
- The exact-cwd transcript resolves when Git discovery fails.
- A real two-caller flow starts with a repository-root turn and continues with a worktree worker turn. The first call uses `--session-id`; the second call uses `--resume` with the same deterministic UUID.

## Test Seam Notes

- Install checkout-identity and discovery patches before computing the deterministic session UUID.
- Match the keyword-only deadline callback in fake Git discovery callables.
- Seed transcripts at paths derived from mocked registered roots. A removed predecessor path is not a current resolver candidate.
- Set an explicit external workspace binding on pipeline worker jobs. The worker rejects a job without a workspace before agent invocation.
- Patch Git subprocess failure at the real boundary when the discovery helper catches that error internally. Do not expect an internal helper to raise when current code handles the failure.
- Reconcile ported tests with current implementation seams. Do not add production shims for symbols or behavior that exist only in a reference branch.
