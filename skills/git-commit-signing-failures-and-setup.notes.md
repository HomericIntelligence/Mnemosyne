# Notes: Git Commit Signing Failures and Setup

Supporting evidence for
[`git-commit-signing-failures-and-setup`](./git-commit-signing-failures-and-setup.md). The complete
prior main is archived in [history](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/git-commit-signing-failures-and-setup.history).

## Case Index

| Case | Source | Verification | Disposition |
| --- | --- | --- | --- |
| GPG email/UID mismatch across blocked PRs | [immutable base source](https://github.com/HomericIntelligence/Mnemosyne/blob/af4676cc2c54565a41c1e196ad964cf8ccc51e5b/skills/git-commit-signing-failures-and-setup.md) | verified-ci | Retained REST diagnosis, canonical noreply identity, full-range re-author/sign, and byte-identical diff |
| SSH signing on a headless host | [immutable base source](https://github.com/HomericIntelligence/Mnemosyne/blob/af4676cc2c54565a41c1e196ad964cf8ccc51e5b/skills/git-commit-signing-failures-and-setup.md) | verified-ci | Retained public-key config, allowed signers, signing-key registration, and email-privacy boundary |
| Cryptographic pr-policy gate | [immutable base source](https://github.com/HomericIntelligence/Mnemosyne/blob/af4676cc2c54565a41c1e196ad964cf8ccc51e5b/skills/git-commit-signing-failures-and-setup.md) | verified-ci | Retained every-commit verification and local-versus-hosted distinction |
| Mnemosyne PR #3021 sibling-head desynchronization | [immutable base source](https://github.com/HomericIntelligence/Mnemosyne/blob/af4676cc2c54565a41c1e196ad964cf8ccc51e5b/skills/git-commit-signing-failures-and-setup.md) | verified-local | Retained patch-replay recovery as partial evidence; no green merge inferred |
| Embedded SSH signature with an unregistered key (operator session, 2026-10) | this amendment | verified-local; gate green pending at publication | Added the in-place verification branch, signature-blob key identification, and the REST-API unsigned failure |
| Stale signing-key path on a restored host (operator session, 2026-10) | this amendment | verified-live | Added the signing preflight: confirm `gpg.format` and `user.signingkey` resolve and the key file exists on the live host before composing or rewriting a commit |
| Unsigned object from a healthy signing host (operator session, 2026-11) | this amendment | verified-ci | Added object-level unsigned classification (`git cat-file`, no `gpgsig` header) and the sole-commit amend boundary |
| Aggregate required job fails as a cascade (operator session, 2026-11) | this amendment | verified-ci | Documented that the aggregate mirrors its named failing dependency; fixing the dependency passes both jobs |
| Hosted path signs or does not sign (operator session, 2026-12) | this amendment | verified-local | Added the hosted-path table: Git Data API commit is unsigned, the UI edit and the Merge API are signed; the UI path was not completed |
| Missing allowed-signers file blocks local verification (operator session, 2026-12) | this amendment | verified-local | Added the missing-file diagnostic and bootstrap: a re-signed object verified in place after the file was built from the public key and the config was set; no second rewrite |
| Conversation-blocked queue admission (operator session, 2026-12) | this amendment | verified-ci | Added the conversation probe row and fix-first recovery: signed fix, resolve remaining outdated thread, re-probe to already-in-queue, queue merged |
| Automated repair series with a placeholder author identity (operator review session, 2026-12) | this amendment | verified-local; review observation, repair not applied | Added the unattributed-changes extra-approval parameter, the DCO-trailer-versus-attribution distinction, and per-introduced-commit REST verification after an automated rewrite |

## Case Details

### Identity and hosted verification

Several commits were locally signed but GitHub returned `no_user` because the author/committer email
did not match an attributable key UID/account identity. Rewriting the full introduced range with the
canonical noreply identity and a registered key produced valid hosted signatures. GraphQL lagged in
some cases, while REST by commit SHA reflected verification promptly.

### Headless SSH setup

The setup case configured `gpg.format=ssh`, used the public-key path, created an allowed-signers file,
and registered the key as type signing. A private email caused an independent push privacy rejection;
switching to the canonical noreply address fixed push acceptance without changing signature validity.

### Sibling lineage

Amending a commit created a same-parent/same-tree sibling SHA. Close/reopen did not adopt it, and
update-branch added a merge whose unsigned ancestor still violated policy. The source session escaped
through a fresh PR, so the preferred patch-replay recovery remains verified-local rather than a
completed merged procedure.

### In-place repair for an unregistered key

A PR-side provenance gate required `verified:true` and `reason:valid` for every commit that an
open PR introduced. One commit, signed with a host-local SSH key, reported `unknown_key` while
earlier commits from a different automation key reported `valid`. The REST record embedded the
signature and the payload, so the single missing item was account-side key registration. Under
documented read-time verification, registering that public key as a signing key moves the
existing commit to `valid` without a rewrite, and a gate re-run then passes. A recreation attempt
through the REST git commit API returned a new commit whose verification was `unsigned`; that
token type received no hosted signature, so the API recreation path did not rescue the repair.
Parsing the embedded SSH signature blob identified which of several local keys had signed; the
local keyring fingerprint alone did not distinguish the keys that the account had registered.

### Unsigned object from a healthy signing host

A required signature-policy check failed on one PR commit although the host signing setup
(`gpg.format=ssh`, a signing-key reference, an allowed signers mapping, and `commit.gpgsign=true`)
was configured and had signed prior commits. The required job's report text named the commit as
having no signature or an invalid one. The stored commit object settled the classification:
`git cat-file commit` showed no `gpgsig` header, so the object carried no signature at all. The
unsigned object had been composed in a different environment than the configured interactive
shell; that environment must have lost or overridden the signing configuration. The chosen repair
was the smallest one: `git commit --amend --no-edit -S` produced a signed sibling with identical
content and identity; `--force-with-lease` published it; the committed verification record then
reported the new object valid (`signature.isValid=true`), and the policy check plus the aggregate
summary gate turned green without further action.

### Aggregate gate cascade

The repository's aggregation job (final verdict of the required run) failed only because a
named dependency job failed; after the dependency succeeded, the aggregate passed without any
separate intervention. Treating the aggregate as an independent defect produced investigation
that found nothing. Read the aggregate's dependency list first, then fix only the named failing
dependency job.

### `unverified_email` with a good local signature

A required provenance check failed with `invalid_signature` for a commit whose local `%G?` was `G`.
The REST verification record named `unverified_email` and `verified:false`. The signing key was
correct and registered; the fault was the commit email. A repository-local `user.email` value had
overridden the correct global identity, so the author, committer, and sign-off all carried an
unattributable placeholder address.

The repair re-signed the single introduced commit with an explicit verified identity and
`--reset-author`, then force-pushed with lease. A commit hook had restored the working tree after
the first amend, so the intended file was staged again before the final amend. The provenance gate
then passed and REST reported `verified:true, reason:valid`. The durable preflight is
`git config --show-origin --get user.email`; `git config --global` is not proof of the effective
identity.

### Hosted path signs or does not sign

The pushing host had no signing key, so every locally created commit was unsigned. The session
tested hosted paths. A commit made with the Git Data API was `unsigned`; the service creates the
object for the token without a signature. A merge commit made with the Merge API (`POST
/repos/<O>/<R>/merges`, base = the PR branch, head = `main`) was `valid`; GitHub signs it. A GitHub UI
upload page accepted the intended file, but the file-content control did not register the file, so
the session did not commit through the UI. The REST check on the new SHA, not the path name,
decided each result.

### Missing allowed-signers file blocks local verification

A pure re-sign amend produced a signed object with an unchanged tree. The next
`git verify-commit` exited non-zero with `gpg.ssh.allowedSignersFile needs to be configured
and exist for ssh signature verification` and printed no `Good "git" signature` line. The
signing configuration named a public key file that existed on the host, but the
allowed-signers config was unset. A candidate file built from fields 1–2 of that public key
verified the same object when supplied through `-c gpg.ssh.allowedSignersFile=...`. After the
config was set to that file, plain `git verify-commit` passed on the unchanged SHA. The
diagnostic split is therefore: signing needs `gpg.format` and `user.signingkey`; local
verification also needs a configured, existing allowed-signers file.

### Conversation-blocked queue admission

CI-backed (operator session, 2026-12). An armed PR with every check green, every introduced
commit verified, and `mergeable` MERGEABLE stayed `BLOCKED` with no queue entry. It was also
behind its base, but the ruleset strict-policy parameter was off, so behind-base alone did not
name the blocker. The `enqueuePullRequest` probe returned `UNPROCESSABLE` with
`A conversation must be resolved before this pull request can be merged. All comments must be
resolved.` Two bot threads flagged one code issue. A single signed fix commit removed the
flagged code; one thread auto-resolved and the other became outdated but stayed unresolved.
Resolving that remaining thread and re-probing returned `Pull request is already in the
queue`; `mergeQueueEntry` showed position 1 in `AWAITING_CHECKS`, and the queue merged the PR
after its merge-group checks passed.

### Automated repair commits with a placeholder author identity

Observed in an independent review of a repaired head (operator review session, 2026-12). The five
newest repair commits were signed with the maintainer's registered key (`git log --format=%G?`
reported `G`), and each had exactly one matching `Signed-off-by` trailer. The author and committer
address was a placeholder test address that mapped to no account. REST reported `verified: false`
with `reason: no_user` for each commit. The active branch ruleset required signed commits and set
`require_extra_approval_for_unattributed_changes: true`; `mergeStateStatus` was `BLOCKED` while the
latest required checks were green and all review threads were resolved. The earlier commits in the
same PR used the account's noreply identity and verified. The review recorded this as a blocking
finding; the rewrite was not part of that read-only review.

### Merge-queue admission held by an unsigned ancestor

CI-backed. `enqueuePullRequest` returned `UNPROCESSABLE` with `Commits must have verified
signatures` for an armed, CI-green PR while the queue showed zero entries and created no
`merge_group` run. After the introduced range was replayed as signed commits (main section 4,
authors preserved), the required gate re-ran green and the merge queue admitted and merged the PR.

## Compaction Disposition

- Kept in main: all diagnostic states, key/identity parameters, complete-range rewrite, content
  preservation, force-with-lease scope, PR-head proof, sibling recovery boundary, the
  in-place `unknown_key` repair, object-level unsigned classification, the sole-commit amend
  boundary, the email-attribution classification and config-origin preflight, the
  aggregate-gate cascade reading, the hosted-path signing table, the missing
  allowed-signers verification bootstrap, the conversation-admission probe row with its
  fix-first recovery order, the unattributed-changes extra-approval rule, the
  DCO-trailer-versus-attribution distinction, and per-introduced-commit REST verification
  after an automated rewrite.
- Moved here: repository-specific PRs, incident chronology, and fleet statistics.
- Archived only: exhaustive status-code tables, command transcripts, and repeated examples.
