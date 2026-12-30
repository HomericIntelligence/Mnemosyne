---
name: git-commit-signing-failures-and-setup
description: "Use when required-signature policy blocks a conflict-free PR; GitHub reports unsigned, no_user, unknown_key, unverified_email, or bad signatures; local cryptographic checks disagree with GitHub; an automated repair series uses a placeholder author address with a matching DCO trailer while REST reports no_user and a ruleset requires extra approval for unattributed changes; noninteractive workers silently fail to sign; a fresh headless host needs SSH signing; a restored host or later session inherits a stale signing-key path; email privacy rejects a push; amend produced a signed sibling that the PR did not adopt; a healthy signing host still yields an unsigned commit; a single-introduced-commit range needs only a tip amend; an aggregate required job fails as a cascade of the named failing job; local verify-commit reports that gpg.ssh.allowedSignersFile needs to be configured and exist; an enqueue probe on a green, armed, BLOCKED PR reports that a conversation must be resolved; a merge-queue repository never admits an armed, CI-green PR and no `merge_group` run appears for it; Diagnose with REST, align identity and registered key, re-sign every affected commit without changing content, verify an embedded signature in place after key registration, separate verification noise from a real fault, and verify the exact remote PR head before merge."
category: tooling
date: 2026-12-08
version: "2.12.0"
user-invocable: false
license: BSD-3-Clause
verification: mixed
tags: [git, commit-signing, gpg, ssh-signing, required-signatures, github, identity, unattributed-changes, dco-trailer, ruleset, headless, force-with-lease, pr-head, isolated-home, gitconfig-scope, ssh-auth-sock, ssh-agent, signer-fallback, no-secret-key, merge-queue, enqueue-probe, conversation-resolution]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/git-commit-signing-failures-and-setup.history"
history-cleanup-date: "2026-09-20"
---

# Git Commit Signing: Failures and Setup

Follow the [agent authority and host permissions policy](https://github.com/HomericIntelligence/Athena/blob/main/docs/policies/agent-authority.md)
for authority, host permissions, security invariants, and stop conditions.

## Overview

A green, conflict-free PR can remain blocked because every introduced commit must satisfy GitHub
signature policy. Local `%G?` proves cryptography against the local keyring; GitHub REST proves
registered-key and identity attribution. A signature can be cryptographically valid and still fail
attribution when the commit email is not verified on the account. Treat those as separate gates,
and treat email-privacy push acceptance as a third gate.

Verification is `mixed`: the core GPG/SSH remediation, the sole-commit sign repair, and the
aggregate-gate cascade reading are CI-backed, while the in-place patch-replay
recovery for a PR head pinned to an unsigned sibling was reconstructed and partially exercised but
not completed through a green merge. Case evidence is in
[the notes](./git-commit-signing-failures-and-setup.notes.md); the exact prior skill is in
[history](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/git-commit-signing-failures-and-setup.history).

## When to Use

- `mergeStateStatus` is BLOCKED although `mergeable` is MERGEABLE and checks are green.
- REST reports `unsigned`, `no_user`, `unknown_key`, `unverified_email`, or another non-valid reason.
- REST reports `unverified_email` while `%G?` is `G`: the signature is valid, but the commit email is
  not verified on the account.
- An automated rebase or repair series leaves a placeholder author or committer address, a matching
  `Signed-off-by` trailer, and a locally good signature, but REST reports `verified: false` with
  `reason: no_user`.
- A ruleset sets `require_extra_approval_for_unattributed_changes`, so unattributed commits need an
  extra approval even when the signature verifies.
- Required checks are green and all threads are resolved, but `mergeStateStatus` is still BLOCKED
  and the introduced commits carry a non-account author address.
- A new checkout or worktree uses a repository-local `user.email` that shadows the correct global
  identity.
- `git log --show-signature` is good but GitHub still marks the commit unverified.
- An agent inherits `commit.gpgsign=true` yet emits unsigned commits in a noninteractive shell.
- A fresh remote/headless host needs GitHub-valid SSH signing.
- Signing configuration from a prior session or host names a key path that the current host does not have.
- Git rejects a signed commit for exposing a private email.
- GraphQL says UNSIGNED shortly after push while REST may already say valid.
- A tip-only amend leaves older commits unsigned.
- A signed amend creates a sibling SHA and the open PR remains pinned to the old head.
- Local `verify-commit` prints `No principal matched` or `invalid key` while the same output also
  says `Good "git" signature`.
- Local `verify-commit` exits non-zero with `gpg.ssh.allowedSignersFile needs to be configured and
  exist for ssh signature verification` and no `Good "git" signature` line, although the commit
  carries an SSH signature block.
- Local `verify-commit` cannot check commits authored by other people.
- Fleet tooling might rewrite a bot or another owners PR.
- A worker runs commands with an isolated `HOME` and `git commit -S` fails with `No secret key`,
  although the same command signs correctly in the interactive shell.
- A required signature gate fails while the host signing setup is healthy: the stored commit
  object has no signature header, so the object was created in an environment that did not apply
  the signing configuration, not by a key-registration fault.
- The introduced range is exactly one commit that only needs a signature: a targeted tip amend
  covers the whole range, and a whole-range re-sign rewrite is unnecessary.
- An aggregate required job fails and its dependency list names the failing job — treat the
  aggregate as a cascade of that dependency, not as an independent defect.
- The enrollment probe returns `A conversation must be resolved before this pull request can be
  merged` while every check is green, signatures verify, and the queue entry is empty.
- A required-signature rule blocks a PR after a push, and the pushing agent has no signing key on
  its host.

## Verified Workflow

### Quick Reference

```bash
gh pr view <N> --repo <O>/<R> \
  --json mergeStateStatus,mergeable,statusCheckRollup,headRefOid
gh api repos/<O>/<R>/pulls/<N>/commits \
  --jq '[.[] | {sha:.sha,verified:.commit.verification.verified,reason:.commit.verification.reason}]'

# Local tripwire after the first commit; G is required.
git log -1 --pretty=format:'%G?'

# Read the effective identity and the config file that provides it.
git config --show-origin --get user.email

# GitHub is authoritative for hosted policy attribution.
gh api repos/<O>/<R>/commits/<sha> \
  --jq '.commit.verification | {verified,reason,signature,payload}'

# A merge queue suppresses the reason on the PR page: ask enrollment directly (jump tests admission).
# UNPROCESSABLE carries the rejected rule; otherwise the PR is (or already is) in the queue.
echo '{"query":"mutation { enqueuePullRequest(input:{pullRequestId:\"<PR-ID>\", jump:false}) { clientMutationId }}"}' \
  | curl -s -X POST -H "Authorization: token $GH_TOKEN" -H "Content-Type: application/json" \
      -d @- "https://api.github.com/graphql"

# Undo a successful probe entry; leave auto-merge armed PRs that are already queued alone.
echo '{"query":"mutation { dequeuePullRequest(input:{pullRequestId:\"<PR-ID>\"}) { clientMutationId }}"}' \
  | curl -s -X POST -H "Authorization: token $GH_TOKEN" -H "Content-Type: application/json" \
      -d @- "https://api.github.com/graphql"
```

### 1. Classify the blocker

`mergeable` reports conflicts, not policy. Query `mergeStateStatus`, required checks, rulesets, and
every PR commit through REST. Use REST immediately after push; GraphQL signature fields can lag.

Distinguish "unsigned" from "signed but not recognized" at the object level. Inspect the stored
commit: `git cat-file commit <sha>` contains a `gpgsig` header for a signed object and no header
for an unsigned one. A missing header proves a divergence at commit time (for example, a
noninteractive worker without the signer configuration), not a key-registration fault. Classify
from this before changing any signing configuration.

| REST reason | Interpretation | Next action |
| --- | --- | --- |
| `unsigned` | Commit has no signature | Configure/prime signing and rewrite every affected commit; a targeted amend covers a sole-commit range (see boundary below) |
| `no_user` | The signature key is registered, but the author or committer address maps to no GitHub account | Set an attributable address on the author and committer, re-sign, then read REST `verified` for every introduced commit and read the ruleset attribution parameter |
| `unverified_email` | Signature is valid, but the author or committer email is not verified on the account | Set the verified email or canonical noreply identity, then re-sign; inspect the config origin first |
| `unknown_key` | The commit carries a signature, but its key is not registered for signing | Register the correct GPG/SSH signing key; the embedded signature then verifies in place |
| `valid` | Signature policy is not the blocker | Inspect missing contexts, reviews, conversations, and issue-link policy |

Record the base SHA, PR head SHA, branch ref SHA, and commit range before rewriting. Do not mutate a
PR you do not own.

#### Select a hosted path that signs

When the pushing host has no signing key, a hosted action can create a signed commit. Not every
hosted path signs. The path that creates the commit object decides the result:

| Hosted path | Result | Use |
| --- | --- | --- |
| Git Data API commit (`POST /repos/<O>/<R>/git/commits`) | `unsigned`: the service creates the object for the token, with no signature | Do not move a ref to it on a signature-gated repository |
| GitHub UI edit or file upload | verified: GitHub signs the object with its own key | Use for a small content change |
| Merge API (`POST /repos/<O>/<R>/merges`) | verified merge commit: GitHub signs it | Use to add base content to an unsigned head |

Check `verified` through REST on the new SHA before you move a ref or report the repair. A hosted path
does not prove a signature only because GitHub runs it.

### 2. Merge-queue read: the one surface that names the blocked rule

With a merge queue enabled, a PR that is armed and CI-green can stay `BLOCKED` with no visible
cause: `mergeable` stays `MERGEABLE`, the required gate passes, queue entries stay empty, and
GitHub never creates a `merge_group` run for the PR. In this mode the PR page suppresses the
policy explanation, and neither the REST PR object nor GraphQL exposes the rejected rule.

The enrollment mutation is the only interface that names the blocked policy. `enqueuePullRequest`
(missing requirement) returns `UNPROCESSABLE` with the exact rejection text; success or
`Pull request is already in the queue` means admission already passed.

| Rejection message | Cause | First action |
| --- | --- | --- |
| `Commits must have verified signatures.` | The repository requires verified commit signatures, and admission verifies every commit in the introduced range — not only the head | Classify each introduced commit (section 1), then rewrite and verify the whole range (section 4) |
| `Required status check "<name>" is expected.` | No successful run of the named check exists for the current head | Wait for the gate that the latest push must trigger |
| `A conversation must be resolved before this pull request can be merged. All comments must be resolved.` | Required conversation resolution is unsatisfied: an unresolved review thread blocks admission, including after its diff line moves | Fix the flagged issue first in a signed commit, then resolve each remaining thread (evidence reply per [the auto-merge entry](./github-auto-merge-ci-gating-merge-method.md)), and re-probe |

After a successful probe, call `dequeuePullRequest` to remove the temporary entry, unless the PR
was already queued by auto-merge. Toggling auto-merge off and on does not surface the admission
reason; that cycle changed nothing in the face of the unsigned-ancestor rejection.

For the conversation row, order matters. Fix the flagged code first and push it as a signed
commit; the fix makes its thread outdated (some threads auto-resolve, the rest stay unresolved),
then resolve each remaining thread. Re-probe: an armed PR returns `Pull request is already in
the queue`, and `mergeQueueEntry` state and position confirm admission. Do not infer this row
from a behind-base count alone: read the ruleset `strict_required_status_checks_policy`
parameter before you rebase for freshness, because a green PR behind its base can still be
blocked by a checkless conversation rule instead.

### 3. Align author, committer, and key

For GPG, the author/committer email must be a UID attributable to the registered key and GitHub
account. The canonical private-email-safe identity is
`<numeric-id>+<login>@users.noreply.github.com`; derive both components from `gh api user`. A custom
`+bot` suffix is not equivalent.

An unattributed address is a separate blocker from an invalid signature. A registered signing key
can produce a locally good signature and a matching `Signed-off-by` trailer while the author and
committer address maps to no account. GitHub then reports `verified: false` with
`reason: no_user`. The `Signed-off-by` trailer does not prove attribution; the author and committer
do. A ruleset can also set `require_extra_approval_for_unattributed_changes: true`, so the PR needs
an extra approval even when the signature verifies. Read the active ruleset parameters before you
report the PR as merge-ready:

```bash
gh api repos/<O>/<R>/rulesets \
  --jq '.[] | select(.target == "branch" and .enforcement == "active") | .id'
gh api repos/<O>/<R>/rulesets/<id> \
  --jq '.rules[] | select(.type == "required_signatures" or .type == "pull_request")'
```

After an automated rewrite, check REST verification for every introduced commit, not only the tip
and not only the trailers:

```bash
git rev-list <base>..HEAD | while read -r sha; do
  gh api "repos/<O>/<R>/commits/${sha}" \
    --jq '[.sha[0:8], .commit.verification.verified, .commit.verification.reason] | @tsv'
done
```

Rewrite the author and committer to an attributable identity before you re-sign. Do not add an
extra trailer or re-sign only the tip.

### A valid signature can still fail email attribution

GitHub binds a commit to an account by the author and committer email. A valid signature on an
email that the account has not verified produces `unverified_email`, not `valid`, even when the
local key and `%G?` are correct.

Read the effective value and its source before you sign. Repository-local configuration takes
precedence over global configuration, and every worktree shares the repository-local file, so a
placeholder identity from an earlier clone can silently override the correct global address:

```bash
git config --show-origin --get user.email
git config --show-origin --get user.name
```

Do not conclude that the identity is correct from `git config --global` alone. When the effective
value is wrong, pass the verified identity to the rewrite itself and reset the author:

```bash
git -c user.name='<name>' \
    -c user.email='<numeric-id>+<login>@users.noreply.github.com' \
    commit --amend --reset-author -S -s --no-edit
```

`--reset-author` is necessary when the existing author identity is the fault. After the amend,
confirm the stored object, not only the working configuration:

```bash
git show -s --format='%an <%ae>%n%cn <%ce>' HEAD
git log -1 --format=%B | grep '^Signed-off-by:'
```

All three identities must resolve to the same verified address. A commit hook can restore the
working tree after an amend; stage the intended files again before the final amend and read the
committed content back.

Pin the signing subkey when multiple secret keys exist. In a noninteractive shell, export a valid
`GPG_TTY` when available and perform a harmless signing/agent-availability preflight before rewriting
history. If `%G?` is not `G`, investigate the signing failure before rewriting; continue independent work.

For SSH signing on a headless host:

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_signing_ed25519.pub
git config --global commit.gpgsign true
git config --global gpg.ssh.allowedSignersFile ~/.config/git/allowed_signers
git config --global user.email '<numeric-id>+<login>@users.noreply.github.com'
gh ssh-key add ~/.ssh/id_signing_ed25519.pub --type signing --title '<host>-signing'
```

Before you compose or rewrite any commit, preflight the configured signing
material on this host. A path recorded by a prior session can be stale after a
home-directory move or host replacement, and signing then fails at commit time:

```bash
git config --get gpg.format
git config --get user.signingkey
test -f "$(git config --get user.signingkey)"   # SSH: the key file must exist now
git config --get gpg.ssh.allowedSignersFile    # SSH verify only; signing does not need it
test -f "$(git config --get gpg.ssh.allowedSignersFile)"   # unset or missing: verify-commit cannot run
git log -1 --pretty=format:'%G?' || true
```

Re-point `user.signingkey` to the real path on this host before you create the
commit. Do not compose a signed commit with a configuration you have not
exercised on the live host.

### An isolated `HOME` silently disables the configured signer

A worker that runs each command with an isolated `HOME` can lose the entire
signing configuration, because `gpg.format`, `user.signingkey`,
`gpg.ssh.allowedSignersFile`, and often `user.name` and `user.email` live only in
`$HOME/.gitconfig`. The failure is misleading: Git does not report a missing
signing configuration. It falls back to the default OpenPGP format and reports
that no secret key exists, which looks like a key-store fault:

```text
gpg: skipped "<key>": No secret key
fatal: failed to write commit object
```

Run the preflight against the isolated environment, not the interactive shell.
A configuration that works in one shell can be absent in the worker:

```bash
HOME=<isolated-home> git config --get gpg.format      # exit 1 means "unset", not "ssh"
HOME=<isolated-home> git config --get user.email
```

Do not copy the whole home configuration into the isolated tree, and do not
treat this as a reason to drop signing. Pass the signing facts to the one commit
command that needs them, so the value is explicit and reviewable:

```bash
git -c gpg.format=ssh \
    -c user.name='<name>' \
    -c user.email='<numeric-id>+<login>@users.noreply.github.com' \
    -c user.signingkey='<path-to-signing-key>' \
    -c gpg.ssh.allowedSignersFile='<path-to-allowed-signers>' \
    commit -S ...
```

Keep the private key out of the isolated tree. Expose its held key through a
stable agent socket that a new shell can still reach, and point
`SSH_AUTH_SOCK` at that socket for the commit. A per-shell socket that the
launching process owns becomes unreachable as soon as that process exits; a
socket at a fixed path survives the shell boundary. Confirm the agent holds the
signing key before you commit:

```bash
SSH_AUTH_SOCK=<stable-socket-path> ssh-add -l
```

Two more traps remain after the signer works:

- A commit hook re-runs `git commit` in a fresh process, so the `-c` overrides
  are lost and the OpenPGP fallback returns. Put the signing values in the
  isolated configuration so the hook's child process inherits them, or use a
  hook-compatible commit path that keeps the same configuration. Do not bypass
  the hook. Use a hook-compatible commit path or the documented host escalation
  path. If the hook still blocks the commit, report the exact command and the
  hook result. Follow the
  [agent authority and host permissions policy](https://github.com/HomericIntelligence/Athena/blob/main/docs/policies/agent-authority.md)
  for authority and stop conditions.
- Verification has the same configuration dependency. Reading `%G?` without the
  allowed-signers file reports `N` (no signature) even when the signature is
  present and correct. Verify with the configuration supplied, and treat a bare
  `%G?` result in an isolated environment as unverified rather than unsigned.

The allowed-signers row contains the email, key type, and public-key body. Registering the key as an
authentication key is insufficient. Adding a signing key may require the interactive
`admin:ssh_signing_key` scope; do not try to bypass that authorization step.

### In-place repair for `unknown_key`

GitHub evaluates a stored signature against the signing keys that the account holds at read
time. A commit that already carries its signature can change from `unknown_key` to `valid` when
the missing key is registered. No new commit object is necessary in this case. Re-run the failed
check after registration. Reserve the rewrite for `unsigned` (no stored signature) and `no_user`
(the disputed identity is part of the commit content). Confirm the result through the hosted
checks before you report the repair as complete.

When several local keys exist, learn which key signed a pushed commit before you register
anything. For SSH, decode the base64 body of the `-----BEGIN SSH SIGNATURE-----` block from the
REST `signature` field. After the `SSHSIG` magic and the version field, the length-prefixed
fields contain the complete public key. Compare its fingerprint with `ssh-keygen -lf <pubkey>`
for each candidate. For GPG, a local `gpg --verify` of the commit names the signing key ID.

### 4. Re-sign the complete introduced range

Fetch the base, set the correct identity/key, preserve the old head, then rewrite every introduced
commit rather than only the tip:

```bash
# A signing failure blocks the active task. Do not use this rebase merely to
# catch up with main; ordinary completed-branch integration belongs to CI/CD.
git fetch origin
old_head=$(git rev-parse HEAD)
git rebase origin/main --exec 'git commit --amend --no-edit --reset-author -S'
git diff "$old_head" HEAD                 # must be empty: content unchanged
git log origin/main..HEAD --format='%H %G? %ae'
```

Every row must be `G` and use an attributable email. A failed hook can leave HEAD unchanged; inspect
the command exit and before/after SHAs rather than assuming amend occurred. Push rewritten history
only with `--force-with-lease` after fetching and confirming no unexpected remote owner update.

#### Sole-commit range boundary

When the introduced range is exactly one commit and only its signature is missing, a targeted
amend covers the whole range; a whole-range `--exec` rewrite replays the pick without changing
the verdict:

```bash
git fetch origin
test "$(git rev-list --count HEAD ^origin/main)" = 1   # exactly one introduced commit
unsigned_head=$(git rev-parse HEAD)                     # content anchor
git commit --amend --no-edit -S
git diff "$unsigned_head" HEAD   # must be empty: content unchanged
git log origin/main..HEAD --format='%H %G? %ae'
git push --force-with-lease origin HEAD:<branch>
```

Do not add `--reset-author` here unless the identity itself must change; `amend` preserves the
existing author and committer.

### 5. Recover a PR-head sibling safely

This pattern remains only `verified-local`. `git commit --amend -S` creates a sibling of the old
commit, not its descendant. A branch ref can move while an open PR remains associated with a stale
or tangled lineage. Close/reopen and update-branch do not sign the unsigned ancestor.

Reconstruct content commits on the correct base:

```bash
base=$(git merge-base origin/main <old-pr-head>)
git format-patch --stdout "$base"..<old-pr-head> > /tmp/pr.patch
git switch <owned-pr-branch>
# Run this rebase only when the active signing task is blocked or the host
# reports a merge conflict; do not use it solely for ordinary main integration.
git rebase origin/main
git am --gpg-sign=<signing-key> /tmp/pr.patch
git log origin/main..HEAD --format='%H %G?'
git push --force-with-lease origin HEAD:<owned-pr-branch>
```

Use a recoverable temporary patch and verify its SHA/content before replay. The equivalent rebase
workflow is acceptable when it produces a clean signed lineage. Confirm GitHub `headRefOid` equals
the remote branch tip and re-query REST verification for every commit. A fresh PR is a last-resort
escape because it abandons reviews and discussion.

### 6. Verify hosted acceptance

After push, poll REST on the exact PR commit SHAs until GitHub reports `verified:true, reason:valid`
or a stable failure. Re-read `headRefOid`; do not verify a signed commit that is not the PR head.
Then inspect required checks and merge state. Local signature, hosted verification, and email privacy
must all pass independently.

### 7. Separate verification noise from a signing failure

`git verify-commit` can report a negative-looking result when signing is correct. Read the
`Good "git" signature` line before you treat the output as a defect.

| Local output | Cause | Action |
| --- | --- | --- |
| `Good "git" signature` then `<file>: invalid key` or `No principal matched` | The `allowed_signers` file that the command used is not valid for this key | Inspect the file the command **actually** read. Do not conclude the repository configuration is wrong |
| `error: gpg.ssh.allowedSignersFile needs to be configured and exist for ssh signature verification` (exit non-zero, no `Good` line) | Signing succeeded, but no allowed-signers file is configured or the configured file does not exist; verification never starts | Bootstrap the file from the public signing key and set the config (below). Do not re-sign or re-amend: the signature is already in the object |
| `using RSA key <id>` then `Can't check signature: No public key` | The commit is GPG-signed by another person; this host is configured for SSH signing | Expected. This says nothing about your commits |
| `Good "git" signature` with no error | Signing and local verification both work | Stop. There is no signing problem |

Confirm the signature type that the commit carries before you diagnose:

```bash
git cat-file -p <sha> | sed -n '/-----BEGIN SSH SIGNATURE-----/p'
git log -1 --pretty=format:'%G?'
```

A `-----BEGIN SSH SIGNATURE-----` block on your commit proves that signing ran. Before you
diagnose a configuration fault, check the exact file in use:

```bash
git config --get gpg.ssh.allowedSignersFile
ssh-keygen -lf "$(git config --get gpg.ssh.allowedSignersFile)"
```

Do not modify the shared `allowed_signers` file because a temporary or self-generated file
failed to parse. A malformed helper file that a test command created is not evidence about
the real configuration.

Bootstrap a missing file only when the config is unset or names a file that does not exist.
Each row is `<principal> <key-type> <public-key-body>`; fields 1–2 of the public key file give
the last two parts. Test a candidate file with `-c` before you persist it, then set the config
and re-verify the same commit object:

```bash
printf '* %s\n' "$(cut -d' ' -f1,2 <path-to-signing-key>.pub)" > ~/.config/git/allowed_signers
git -c gpg.ssh.allowedSignersFile=~/.config/git/allowed_signers verify-commit HEAD
git config --global gpg.ssh.allowedSignersFile ~/.config/git/allowed_signers
git verify-commit HEAD   # expect: Good "git" signature for * ...
```

Use a principal pattern that the signer accepts (for example `*`, the account login, or the
commit email) instead of `*` when a narrower row is required. Do not store a private key or a
real public-key body in guidance or notes.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Trust `mergeable` | MERGEABLE was read as policy-ready | It excludes required-signature policy | Inspect `mergeStateStatus` and commit verification |
| Trust local GPG | `%G?` was good | GitHub could not attribute the email/key | REST verification is authoritative for hosted policy |
| Trust `git config --global user.email` | Assumed the global identity defined the commit | A repository-local placeholder overrode it; the signature was valid but GitHub reported `unverified_email` | Read the effective value with `git config --show-origin --get user.email` before signing |
| Sign only the tip | Amended the latest commit | Older introduced commits remained unsigned | Rewrite and verify the whole range |
| Omit `--reset-author` | Re-signed with stale bot identity | `no_user` persisted | Reset to an attributable identity during rewrite |
| Treat a matching `Signed-off-by` trailer and a locally good signature as hosted compliance after an automated rewrite | An automated repair series used a placeholder author and committer address while a registered key signed the commits | REST reported `verified: false` with `reason: no_user`; the ruleset also required extra approval for unattributed changes, and `mergeStateStatus` stayed BLOCKED although required checks were green and all threads were resolved | Read REST `verified` for every introduced commit and read the ruleset attribution parameter before you report signing compliance; reset the author and committer, not only the trailer |
| Rely on default key | Multiple keys existed | A foreign/unregistered key signed the commit | Pin the registered signing key |
| Trust GraphQL immediately | Saw transient UNSIGNED | Signature state lagged REST | Poll REST by SHA |
| Register SSH key as auth-only | Uploaded without signing type | GitHub had no signing key for verification | Use `--type signing` |
| Re-sign another owners PR | Fleet rewrite included bots | Native signatures and ownership were damaged | Scope to owned PRs only |
| Amend into a sibling | Force-pushed a same-parent signed SHA | The PR still introduced unsigned/tangled lineage | Replay patches on the correct base and verify head identity |
| Merge/update over unsigned history | Added a merge commit | Required signatures checks all introduced ancestors | Replace the lineage; do not cover it with a merge |
| Treat a healthy host as the proof for signed output | A required gate failed while `gpg.format`, `user.signingkey`, and `commit.gpgsign` were all healthily set | The stored object had no signature; the fault was in the environment that composed the commit, not in the configuration | Classify with `git cat-file commit <sha>` first; a missing `gpgsig` header means re-sign, not re-configure |
| Re-sign the whole range for a singleton | Ran a full range `--exec` rewrite where exactly one introduced commit needed a signature | Unnecessary replay churn and a second force-push for identical coverage | Count the introduced range; a singleton with a compliant message needs only a tip `--amend -S` |
| Diagnose an aggregate gate as an independent defect | Investigated the summary job after the named policy job already reported the failure | The aggregate mirrors its failing dependencies; there was no separate defect | Read the dependency list; fix the named failing job and the aggregate follows |
| Recreate the commit through the REST git API | Created a commit with `gh api repos/<O>/<R>/git/commits` to obtain a hosted signature | The created commit returned `unsigned`; that token type received no hosted signature | Register the signing key or use a signing-capable hosted path (section 1); check `verified/reason` before you move the ref |
| Treat `No principal matched` as a broken config | Reported the shared `allowed_signers` file as malformed without reading it | The file was valid and unchanged; the message came from a malformed temporary file that a test command generated | Read the `Good "git" signature` line and inspect the file that the command actually read |
| Treat a missing allowed-signers file as an invalid signature | `verify-commit` exited non-zero with `gpg.ssh.allowedSignersFile needs to be configured and exist` after a successful `-S` amend, with no `Good` line | Signing had succeeded; only local verification configuration was absent, so the signature was never checked | Confirm the SSH signature block is present, bootstrap the allowed-signers file from the public key, test it with `-c`, set the config, and re-verify the same object. Do not rewrite the commit again |
| Treat `Can't check signature` on a base commit as a fault | Diagnosed a signing problem from commits authored by other people | Those commits are GPG-signed and the host uses SSH signing, so the check cannot succeed | Test your own commit, not the base history, when you diagnose signing |
| Trust a recorded key path | Reused the signing-key path that a prior session recorded | The path did not exist on the current host; signing failed when composing the commit | Preflight `gpg.format` and `user.signingkey`, and confirm the key file exists on the live host before you commit |
| Trust arming as the diagnosis | Re-armed every stuck PR and re-polled for over half the session | Auto-merge status reports intent, never the admission reason; the queue simply never scheduled a batch | Probe the enrollment mutation (section 2) at the first unexplained long BLOCKED |
| Guess the admission cause from PR state | Read BLOCKED + behind-base + green checks as a freshness or signature fault | Admission had failed on conversation resolution; the strict up-to-date policy was off, so behind-base was not the named rule | Probe `enqueuePullRequest` first (section 2); let the exact `UNPROCESSABLE` text select the repair |

## Results & Parameters

| Invariant | Required value |
| --- | --- |
| Local signature | `%G? == G` for every introduced commit |
| Hosted signature | REST `verified == true`, `reason == valid` |
| Identity | Verified email or `<id>+<login>@users.noreply.github.com` |
| Identity source | `git config --show-origin --get user.email` resolves to a verified email or canonical noreply; author, committer, and sign-off agree |
| DCO versus attribution | A matching `Signed-off-by` trailer does not prove hosted attribution; REST `verified` on every introduced commit does |
| Attribution rule | Read the ruleset `require_extra_approval_for_unattributed_changes`; unattributed commits can block merge even when the signature verifies |
| Automation rewrite check | Reset the author and committer to an attributable identity, then verify every introduced commit through REST, not only the new tip |
| SSH key registration | Signing key, not authentication-only |
| Signing preflight | `gpg.format` set, `user.signingkey` set, and the key file present on this host |
| Verification preflight (SSH) | `gpg.ssh.allowedSignersFile` set and the file exists before you require a local `verify-commit` pass; a missing file blocks verification, not signing |
| Content preservation | `git diff <old-head> HEAD` empty after pure re-sign |
| In-place key repair | `unknown_key` only: register the key, re-run the check, no force-push |
| Object classification | `git cat-file commit <sha>`: `gpgsig` present means signed, missing means unsigned |
| Hosted path | Git Data API commit → `unsigned`; GitHub UI edit/upload and Merge API → verified; confirm with REST `verified` on the new SHA |
| Range scope | Exactly one introduced commit → targeted tip amend; more → whole-range rewrite |
| Aggregate gate | Fix the named failing dependency; the aggregate follows |
| Rewrite push | Owned branch, fetched remote, `--force-with-lease` |
| PR-head proof | `headRefOid` equals verified remote tip |
| Queue reason | No PR-state field carries it; read the `enqueuePullRequest` UNPROCESSABLE message |
| Conversation admission | Probe names unresolved threads: fix the flagged code in a signed commit, resolve remaining threads, re-probe to `already in the queue`, and confirm `mergeQueueEntry` |
| Admission chain verdict | Every introduced commit must be valid at queue admission; a valid tip does not cover an unsigned ancestor |
| Fleet scope | Author/owner allowlist; never rewrite third-party PRs |

## Verified On

- Core GPG/SSH workflows: CI-backed cases across the repositories indexed in notes.
- Sole-commit sign repair and aggregate-gate cascade reading (operator session, 2026-11):
  CI-backed; GraphQL `signature.isValid` reported true directly after a `--force-with-lease`
  push, and both the named policy check and the aggregate gate passed.
- Sibling/patch-replay recovery: `verified-local`, not demonstrated through a merged green gate.
- In-place `unknown_key` repair and the REST-API unsigned result: `verified-local`, one operator
  session (2026-10); the in-place repair is documented GitHub behavior, and the green check was
  pending at publication.
- `unverified_email` identity repair: CI-backed, one operator session (2026-11). A
  repository-local placeholder email overrode the verified global identity. Re-signing with an
  explicit verified identity and `--reset-author` made the provenance check pass, and REST
  reported `verified:true, reason:valid`.
- Hosted path selection (operator session, 2026-12): verified-local. On a repository with a
  required-signature rule and no signing key on the pushing host, a Git Data API commit read
  `unsigned`, while merge commits created by the Merge API read `valid`. A GitHub UI upload
  produced a signed commit through a path that could not complete in the session, so its
  signature was not observed.
- Missing allowed-signers bootstrap (operator session, 2026-12): verified-local. A pure
  re-sign amend kept the tree unchanged, but `git verify-commit` exited non-zero because
  `gpg.ssh.allowedSignersFile` was unset. A candidate file built from the public signing key
  verified the same object through `-c`; after the config was set, plain `git verify-commit`
  passed on that unchanged SHA. No second rewrite was needed.
- Conversation-blocked admission (operator session, 2026-12): verified-ci. An armed, all-green
  PR stayed `BLOCKED` with an empty queue entry; the probe returned the conversation message
  (the ruleset strict-policy parameter was off, so behind-base was not the named cause). A
  signed fix for the flagged code, resolution of the remaining outdated thread, and a re-probe
  (`already in the queue`) admitted it; the merge queue then merged it.
- Automated repair series with a placeholder author identity (operator review session, 2026-12):
  verified-local. Five commits in one reviewed head were signed with a registered key and had one
  matching DCO trailer each, but used a placeholder author and committer address. REST reported
  `verified: false`, `reason: no_user`; the active ruleset required signatures and extra approval
  for unattributed changes; `mergeStateStatus` was BLOCKED while the required checks were green and
  all review threads were resolved. The review reported this blocker; the rewrite was not part of
  that read-only session.

## Companions

- [Case notes](./git-commit-signing-failures-and-setup.notes.md)
- [Version history and exact superseded snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/git-commit-signing-failures-and-setup.history)
