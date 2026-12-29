# evidence-citations-bind-declared-base — Evidence Notes

Privacy-safe supporting evidence for the main skill. Repository, branch, issue, host, and path identifiers are generalized per the privacy rules.

## Source context

A canonical issue-plan review exchange ran in a repository whose shared checkout sat on an unrelated branch. The plan declared a worktree start commit and verified that the remote default branch equaled that commit. The ancestry check passed. The author did not compare the checkout `HEAD` with the declared base, so all line citations came from the working tree.

The checkout `HEAD` was on a branch whose merge-base with the declared base was several commits behind it. Some cited files were byte-identical between the checkout and the base; others differed by several lines, and one cited documentation page differed by about one thousand lines.

## Round 1 review finding

The reviewer re-derived the citations against the declared base and reported these classes of stale binding:

- Line ranges in a configuration recipe were shifted by four lines; the base file had 61 lines, not 65.
- An argument list in the same recipe was cited at `:26-47`; at the base it was `:22-43`.
- A documentation prohibition was cited at a line beyond the base page length; the base line was different.
- An image mapping in a test module was at `:81` at the base, not `:83`.
- An operator command name and an environment variable literal that were cited from the stale tree had zero matches in the entire base tree. The documented typed command at the base used a different spelling.
- A validation subcommand took required `--validator` and `--container-engine` arguments at the base; the stale invocation omitted them.
- A test receipt reported from the stale checkout did not prove the base.

## Round 2 repair

- `git rev-parse HEAD` and `git merge-base HEAD <base>` identified the stale checkout: `HEAD` was on another branch, four commits behind the declared base.
- Every cited line was re-derived with `git show <base>:<path>` and `git grep <base>`; no checkout change was made.
- `git diff --name-only <stale> <base>` over the cited paths split 16 byte-identical files from 7 changed files. Only the changed files needed new line coordinates.
- A detached worktree at the declared base was created with `umask 022` and `git worktree add --detach`. Script modes materialized as `0755`. The worktree was removed after the run.
- The host shared mount lacked extended-attribute and ACL support; the focused pytest runs used an ext4 temporary directory through `TMPDIR`.
- Base receipts: three focused modules of one validator suite passed `122` tests; a second suite passed `84` tests; one focused configuration node passed `1` test.

## Outcome

The author answered the finding with kind `fix` and the corrected citation map. The updated plan was published through the exchange helper with an exact-byte update of the retained plan comment; the read-back verified. Reviewer round 2 returned `GO` with the finding `resolved`.

## Limits

- The source session is one review exchange in one repository.
- The reviewer round 2 verdict is recorded in the forge exchange; no continuous-integration job was part of the lesson source.
