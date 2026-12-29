# Git Worktree Parallel Execution Lifecycle Notes

Supporting case evidence for
[`git-worktree-parallel-execution-lifecycle.md`](git-worktree-parallel-execution-lifecycle.md).
The byte-exact prior main is archived once in the history companion and is not duplicated here.

## Case Index

| Case | Source | Verification | Disposition |
| --- | --- | --- | --- |
| Split one issue across isolated owners | ProjectScylla [issue #1887](https://github.com/HomericIntelligence/Scylla/issues/1887), [PR #1932](https://github.com/HomericIntelligence/Scylla/pull/1932), and [PR #1933](https://github.com/HomericIntelligence/Scylla/pull/1933) | verified-ci | Successful split with explicit ownership |
| Remote branch collision and partial contamination | ProjectAgamemnon [PR #386](https://github.com/HomericIntelligence/Agamemnon/pull/386), [PR #398](https://github.com/HomericIntelligence/Agamemnon/pull/398), and [PR #401](https://github.com/HomericIntelligence/Agamemnon/pull/401) | verified-ci | Unique branch names; rebuild contaminated branch by cherry-pick |
| Shared-checkout contamination | ProjectAgamemnon [PR #407](https://github.com/HomericIntelligence/Agamemnon/pull/407), [PR #409](https://github.com/HomericIntelligence/Agamemnon/pull/409), and [PR #410](https://github.com/HomericIntelligence/Agamemnon/pull/410); ProjectOdyssey [PR #5363](https://github.com/HomericIntelligence/Odyssey/pull/5363) | verified-ci | Dedicated worktrees; consolidate already-tangled commits |
| Closed `cherry=+` branch was superseded | ProjectHephaestus [PR #586](https://github.com/HomericIntelligence/Hephaestus/pull/586); content via [#583](https://github.com/HomericIntelligence/Hephaestus/pull/583), [#585](https://github.com/HomericIntelligence/Hephaestus/pull/585), and [#587](https://github.com/HomericIntelligence/Hephaestus/pull/587) | verified-local | PR/content/path evidence over cherry count |
| Foreign repository under a worktree-looking path | [Immutable source snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1ae0cb498e5250c341c2a4bf585f97e2a28060af/skills/git-worktree-parallel-execution-lifecycle.md) of the ProjectHephaestus cleanup audit, 2026-06-15 | verified-local | Remote mismatch made directory out of scope |
| Cross-process create race | ProjectHephaestus [issue #1567](https://github.com/HomericIntelligence/Hephaestus/issues/1567), [PR #1568](https://github.com/HomericIntelligence/Hephaestus/pull/1568) | verified-local; CI pending at capture | Reusable `fcntl.flock` helper around sweep/allocation |
| Submodule worktree removal refusal | [Immutable source snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1ae0cb498e5250c341c2a4bf585f97e2a28060af/skills/git-worktree-parallel-execution-lifecycle.md) of the Odysseus cleanup, 2026-07-13; ProjectOdyssey [PR #5582](https://github.com/HomericIntelligence/Odyssey/pull/5582) context | verified-local | Plain remove and deinit failed; force command handed to user |
| First-writer-wins shared branch | [Immutable source snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1ae0cb498e5250c341c2a4bf585f97e2a28060af/skills/git-worktree-parallel-execution-lifecycle.md) of the ProjectHephaestus design review, 2026-07-26 | unverified | Proposed typed ownership/admission contract |
| NUL-safe porcelain parser | [Immutable source snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1ae0cb498e5250c341c2a4bf585f97e2a28060af/skills/git-worktree-parallel-execution-lifecycle.md) of the ProjectHephaestus cleanup plan, 2026-08-06 | unverified | Proposed `--porcelain -z` stateful parser |
| Creation helper failed on an old Git | Observed local case, 2026-12 | verified-local | Native fallback; helper reported broken in the delivery report |
| Bulk cleanup with in-progress Git state | Observed local cleanup, 2026-12-17 | verified-local | Archive per-worktree merge/rebase state before removal; deepest-first nested order |
| Bulk snapshot classification and staged index reverts | Observed local cleanup, 2026-12-23 | verified-local | Commit-associated PR lookup, older-commit staged snapshot matching, and live HEAD recheck before removal |
| Nested repositories in a bulk cleanup deletion set | Observed local cleanup, 2026-12-23 | verified-local | Resolve common Git directories before deletion; fetch needed commits to a persistent repository; keep internal common directories for retained dirty worktrees |
| Ignored-file removal behavior of `git worktree remove` | Probe, 2026-12-23 | verified-local | Plain status omitted ignored files, and removal without `--force` deleted them; classify ignored paths before cleanup |
| Transient plain-removal refusal with ignored-only status | Probe, 2026-12-28 | verified-local (anomaly; mechanism unconfirmed) | Two verbatim refusals while `status --porcelain --ignored` showed only ignored paths; later verbatim reruns succeeded; verify tracked cleanliness and retry the plain removal once before preserving |
| Merged PR with patch-equivalent follow-up tip | Observed local cleanup, 2026-12-26 | verified-local | Match each local-only commit to an upstream commit by stable patch-id; archive the tip before removal |
| Partial worktree removal left an unregistered directory | Observed local cleanup, 2026-12-26 | verified-local | Verify remaining paths against the audited `HEAD` tree and approved ignored paths; remove the directory and prune |

## Detailed Evidence

The cross-process race occurred when two separate CI-driver subprocesses swept the same issue and
both attempted `git worktree add` for one path. Each process had its own `threading.Lock`, so both
passed the path-existence preflight. The remediation extracted a reusable advisory file-lock helper
and guarded the whole sweep. Local evidence recorded 2,017 unit tests plus clean mypy and Ruff;
GitHub CI was still pending when captured, so the main skill remains `unverified` rather than
promoting the mixed body of evidence.

The submodule cleanup case established that a clean worktree can still be unremovable when it has
initialized submodules. `git submodule deinit -f` did not make plain `git worktree remove` succeed.
Because force removal and branch deletion were safety-blocked, the operator received exact commands
and executed them. This is procedural evidence, not a claim that force cleanup is universally safe.

The branch-ownership and delimiter-safe parser entries are design reviews. Their invariants are
kept in the main because omitting them changes implementation decisions, but their unverified status
must remain visible until a shipped implementation and behavior tests exist.

The capacity-failure case came from a long-lived agent home with several hundred worktrees. Writes
failed with a no-space error while the filesystem reported terabytes free. The first delegated
cleanup removed about 20 clean, landed worktrees before it reached a 10-minute command limit. After
that, directory creation worked again, and the remainder ran in the background. The evidence shows
a correlation only: no quota query was run, so the exact limit stays unconfirmed. Running services
kept fresh status records during the failure, so the failure did not stop them.

The bulk-cleanup case came from a long-lived agent home with about 445 worktrees and a few dozen
open pull requests. A read-only audit script classified every worktree, and a dry-run list was
reviewed before removal. The removals ran in the background. About 68 worktrees remained afterward:
open-PR trees, locked trees, trees with recent activity, release trees, and the owner's own tree.
About 64 dirty worktrees had content that differed from trunk, so they received an archive. The
others matched trunk and received none. Some archives came from squash-merged work that differed a
little from trunk, so a follow-up prune stays useful. The tidy tool for this job exceeded a
foreground time limit, and the installed Git was older than the stale-worktree mode needs, so a
script did the work. Separately, 169 old record directories belonged to another user with mode 0700.
They returned "Permission denied", so the owner received the exact `rm` command, and the empty
state was verified afterward. The counts are approximate and come from one session.

The creation-helper case came from a fresh worktree preparation in a repository client whose Git
was too old for `git worktree list --porcelain -z`. The helper rejected the construction at the very
start of preparation, before any worktree was created. The observed signature was a hard preflight
error (`error: unknown switch \`z\``, exit 128) from the CLI call. The installed build was
Git 2.34.1. A native fallback sequence (branch and path absence checks against the exact base SHA,
then `git worktree add -b &lt;branch&gt; &lt;path&gt; &lt;base&gt;`) produced the same isolated worktree the helper
would have created. The native sequence recorded the same checks and the same exact base SHA, so
the fallback stayed within the same contract as the helper. The helper was reported broken honestly
in the delivery evidence instead of claiming success through a patched wrapper. The global
helper-failure policy is not verified beyond this one local case; treat the branch as `unverified`.

The in-progress cleanup case came from a large worktree inventory that included old merge and rebase
worktrees with staged conflict resolutions and sequencer state. A worktree diff and untracked-file
copy alone would not preserve the marker files and merge/rebase directories in each per-worktree Git
directory. The cleanup copied those files, wrote staged and unstaged binary diffs, archived
untracked files, wrote hidden refs for worktree tips, and logged each removal. Registered worktrees
nested inside another worktree were removed deepest first. One stale rebase had a commit-message
editor still open days later; after archiving the staged diff and rebase directory, only the exact
processes whose commands named that worktree Git directory were terminated before the abort and
removal. This is local procedural evidence, so the main skill remains `unverified`.

The bulk snapshot classification case came from a large worktree registry with detached heads,
renamed local branches, and staged-only trees. Branch-name PR lookup missed many snapshots. The
commit-associated PR endpoint returned associations for 35 of 104 queried tips; merged PRs carried
`state=closed` with a non-empty `merged_at`, while 404 and empty results stayed for content review.
Staged-only trees included an index that matched an older ancestor commit and sample blobs that
matched historical commits through `git log --all --find-object`; these were reverted snapshots,
not new work. One approved path advanced its HEAD between verification and execution; the live
recheck skipped it. No identifying repository or path is retained.

The nested-repository cleanup case came from a bulk deletion of scratch and build trees that held
nested repositories. Some retained worktrees had Git directory pointers into repositories inside
the deletion set. Removing those repositories removed branch refs and objects for the linked
worktrees, and the retained worktrees could no longer resolve their Git directory. A second pass
resolved `git rev-parse --git-common-dir` for every worktree, kept the internal common Git
directories that retained dirty worktrees depended on, and fetched each deleted worktree's `HEAD`
into a persistent repository as a hidden `refs/archive/` ref before deletion. Verification confirmed
each fetched commit existed in the persistent repository. No identifying repository or path is
retained.

A throwaway repository probe recorded no output from `git status --porcelain` while
`git status --porcelain --ignored` reported one ignored file. `git worktree remove` without
`--force` removed the worktree and deleted that file. The cleanup guidance now requires ignored-path
classification before removal. No identifying repository or path is retained.

The merged-tip cleanup case came from clean worktrees whose local tip differed from the recorded
merged PR head. One branch held the merged PR head plus a later review commit. Both patch
identifiers matched commits already on the default branch from two merged PRs with different SHAs.
The cleanup recorded the matches, archived each worktree tip under a hidden ref, removed the clean
worktree and local branch, and pruned the worktree registry. Another set of merged-PR worktrees
whose tips were in the merged PR commit list waited for owner selection before removal; unmerged,
closed-unmerged, no-PR, dirty, active, and recent worktrees stayed. No identifying repository, path,
or PR number is retained.

A bulk cleanup had two partial worktree removals. In one, the process stopped after Git removed the
registration and `.git` file but before it deleted the directory. In the other, `git worktree
remove` exited with `Directory not empty` after it removed the registration. In both cases the
directory remained with tracked files and ignored cache paths, and `git worktree list` omitted the
path. Comparing remaining files with `git ls-tree -r --name-only` for the audited `HEAD` commit plus
approved regenerable paths found no extra files. Direct removal of the verified directory and
`git worktree prune` completed cleanup. Other worktrees appeared during the same cleanup from
active sessions; they were outside the audited candidate list and were not removed. No identifying
repository or path is retained.

A shared-storage bulk cleanup confirmed the ignored-file removal behavior on Git 2.56.0 across a
controlled matrix: flat and nested ignored files, invoked from inside and outside the target, were
all removed by plain `git worktree remove` together with their ignored contents. The same probe
sequence nevertheless refused twice with "contains modified or untracked files" while
`git status --porcelain --ignored` showed only ignored entries; four later verbatim reruns and an
eight-case matrix all succeeded. The mechanism is unconfirmed; shared-filesystem metadata timing
during rapid create-then-remove is a candidate. The operational rule: on refusal, verify tracked
cleanliness separately, retry the plain removal once, and preserve only if the refusal persists.

The same cleanup established four supporting rules. First, worktree registration is repo-scoped,
not path-scoped: a worktree physically under one repository's tree can belong to another
repository, and two candidate sets were silently missed when enumeration was driven by path
patterns instead of each owning repository's `git worktree list`. Second, a nested worktree inside
a parent's ignored build directory was destroyed by the parent's removal before a guard existed;
deepest-first ordering plus a registered-path guard under each removal target prevented recurrence.
Third, detached heads held by no ref were preserved as campaign-scoped archive branches before the
directories became removable; sole-copy repositories were bundled with explicit worktree HEADs and
verified. Fourth, stale remote-tracking refs produced false local-only positives; per-commit
existence queries against the forge resolved part of the candidate set and confirmed the remainder
as sole copies. A dependency-locked cleanup CLI in the same campaign prompted per candidate over
stdin with no non-interactive interface, so headless runs aborted at EOF; plan a guarded native
fallback or attach a terminal, and note that the delegated tool also deletes merged branches,
which must be scoped out when only directories are approved. No identifying repository, path, or
PR number is retained.

## Provenance

- Superseded main SHA-256:
  `a72e336252a0c5601cbff5611f3aacd26fe7091f5b6e7a3033e8588147c8e261`
- Issue #3335 base: `1ae0cb498e5250c341c2a4bf585f97e2a28060af`
- Old/new version: `1.7.0` → `2.0.0`
