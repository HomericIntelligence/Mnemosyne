# Notes — runbook-step-chain-contract-validation

Privacy-safe supporting context for `skills/runbook-step-chain-contract-validation.md`.
Supporting evidence only; the main skill carries every rule it needs.

## Source session (generalized)

A production cutover runbook of numbered Bash step scripts was executed by a
fresh-context coding-agent executor with three rules: run the steps in order,
stop on the first failure, and ask the helper before any script edit. The
helper owned script fixes; the executor owned runs and reports.

Three runs exposed three cross-step contract bugs, one per run:

1. **Clean-tree preflight vs pipeline helper file.** A patch-application step
   (step 19b) refused to start because a checkout-populating step (step 19)
   had written an untracked environment file into the checkout. The gate was
   `git status --porcelain` with default untracked-file behavior. The
   executor stopped and reported the exact porcelain entry instead of
   deleting the file or relaxing the gate.

2. **Sourced env file used as an interpreter directory.** The proof command
   expanded `"$DEPLOY_P_VENV/bin/python"`, but the variable held the sourced
   environment file path, so the run died with exit 126 `Not a directory`.
   The interpreter actually lived under the checkout's `.venv/bin`. The proof
   had never executed successfully; an earlier executor run had surfaced a
   different failure before reaching it. Additionally, the idempotent
   already-done branch would have exited 0 without running the proof at all.

3. **Marker format drift.** The marker file's first line was `P <revision>`
   (provenance prefix), while the rerun check used a whole-line grep for the
   bare revision. The mismatch forced the re-apply branch, which then failed
   on the by-design-dirty checkout. Fix: one exact line contract
   (`P <revision>` on both sides).

After each report the helper fixed the script, and the chain resumed from the
interrupted step. The full operator-free segment (checkout, patch + import
proof, rollback snapshot) then ran green. Nothing in production changed during
the loop; the failing steps were read-only toward live state by design.

## Why the entry defers to the clean-checkout skill

The session's deploy scripts locally tolerated the untracked helper file by
restricting the preflight to tracked files. The canonical
`automation-clean-checkout-intermediate-artifacts` rule records that exact
suppression as a failed approach for trust-boundary gates, because it hides
ambient content from later consumers. The durable rule for every new gate is
the canonical one: put the helper outside the checkout or ignore it
(`git/info/exclude` works for a detached worktree without changing the shared
`.gitignore`). The main skill instructs accordingly and does not bless the
suppression variant.

## Second source session (generalized)

A rollback drill selected a completed run that held saved material. The candidate
manifest matched the digest in the run ledger, the cutover had the required stop
marker, and the saved tree held an executable service command. These checks did
not establish readiness for the requested scenario:

1. Active, candidate, and saved release identities were equal. The selected run
   could not exercise a saved-release mismatch. A later state-changing command
   could restore records, but even a successful restore would not have supplied
   evidence for that scenario.
2. The exact bound manifest failed the deployed read-only commands. One recorded
   artifact directory had become a symbolic link after capture. The current
   reader required the recorded path itself to equal its resolved path. The
   digest stayed valid because the manifest bytes did not change, while the
   filesystem meaning of its path field did change.

The read-only plan failed before it printed its guard verdict. The executor did
not edit the bound manifest, choose a substitute manifest, bypass validation,
confirm activation, or stop the live component. A final read-only check found the
original live process still present and no mutation receipts.

## Third source session (generalized)

A review of a cutover chain found a credential-environment gap before its
stop-then-start step ran.

1. **The standard credentials file did not contain the expected key.** The
   owner-only credentials file in the deployment root existed with mode 0600.
   It held API-key fields only. A per-cluster credentials file also lacked the
   database connection string. An earlier rotation script rewrote the file with
   a regular expression for the connection-string line. The expression matched
   no line, and the script still reported success.
2. **The live service got the credential from an explicit start assignment.**
   The old service start script read an owner-only bridge environment file and
   passed the connection string and CA bundle path as explicit child
   environment assignments. The live process environment contained both
   variables.
3. **The migration command reads only its process environment.** The migration
   step bound to the live context passed only the client root. It did not unset
   the connection-string variable, but the invoking shell was not verified to
   carry it. The command resolves the value from its process environment and
   does not read the credentials file.
4. **The replacement step omitted the same inputs.** The planned bounce step
   started the new service with its source path and context only. The new code
   uses a database-backed authority for each authenticated request and reads
   the connection string from the process environment. Without the value, the
   replacement would start and refuse every request. Its readiness check would
   time out after the old service had already stopped.
5. **The release-execution layer treats the connection string as a forbidden
   ambient selector.** The release executor lists that variable and related
   database variables as forbidden ambient selectors. A fix must satisfy that
   contract, not export the variable into the release environment.
6. **Disclosure during diagnosis.** Direct reads of the credentials files
   printed live credential values into the session transcript. Only file mode,
   owner, key names, and lengths were needed. The exposed values need rotation.

The planned fix was to derive the connection string from the owner-only bridge
file cited by the start script, pass it explicitly to the migration and the
replacement, and fail before the stop if the source is absent. The session
ended before the patch and chain run occurred. No live step ran with this
change.

## Verification

- The import proof executed successfully against the patched checkout after
  the interpreter-path fix (explicit OK output from the patched modules).
- The rerun path executed the shared proof before exit after the marker
  format fix.
- The rollback-snapshot step ran green afterward through the same executor
  contract, with the log and report preserved in the session evidence.
- No CI or product-test evidence exists; the rules were exercised during a
  live operational rehearsal (`verified-live`).
- The second scenario supplied live read-only evidence for the identity and
  manifest-load gates. Its rollback, activation, and replacement-start behavior
  did not execute. This evidence does not claim a successful rollback or start.
- The third scenario is static review evidence: source files and the live
  process start script were read, and the planned chain did not run after the
  finding. It does not claim a live execution of the credential fix.
