---
name: runbook-step-chain-contract-validation
license: BSD-3-Clause
description: "Validate a hand-authored sequence of deploy or cutover step scripts as one ordered chain, not step by step. Use when (1) an executor with stop-on-first-failure runs a numbered runbook and each run exposes one new failure that an artifact or contract of a previous step causes (a clean-tree preflight rejects a helper file the pipeline itself wrote, a sourced environment-file path is expanded as an interpreter directory, an idempotency marker is written and read in different line formats), (2) an idempotent rerun branch can skip the verification that a later fix changed, (3) every step needs one cheap proof shared by its apply branch and its already-done branch, (4) the first run of the chain is the live run because no rehearsal lane or rehearsal time exists (check flags, option positions, and launch targets statically), (5) a step stops a running component and then starts its replacement (prove the replacement can start before the stop, including every credential environment input it reads), or (6) a rollback drill reuses a bound manifest or must prove a specific release mismatch (prove scenario eligibility and input validity through the deployed read path)."
category: debugging
date: 2026-10-29
version: "1.3.0"
user-invocable: false
verification: verified-live
tags: [runbook, deployment, static-contract-check, stop-then-start, credential-environment, no-rehearsal, cutover, rollback, saved-manifest, scenario-identity, canonical-path, step-scripts, chain-rehearsal, executor-loop, idempotency, marker-contract, path-role-naming, preflight-gate]
---

# Validate a Deploy Runbook as One Ordered Chain, Not Step by Step

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-29 |
| **Objective** | Make a numbered sequence of deploy/cutover step scripts executable end to end the first time an executor runs the chain. |
| **Outcome** | Successful — a full-chain rehearsal with a fresh-context executor (stop on first failure, ask before any script edit) surfaced three cross-step contract bugs that per-step review could not see. One bug appeared per run, with precise evidence. After each fix the chain restarted from the interrupted step. The operator-free segment of the cutover ran green. A later rollback drill stopped before mutation when read-only validation showed that its bound input was unreadable and its identities did not form the intended mismatch. A later review of a cutover chain found that a stop-then-start step would launch the replacement without the credential environment inputs its commands read; the finding stopped that chain in review before the live stop ran. |

Cross-step contract bugs live between steps: step N fails on something step
N-1 produced. Each step passes isolated review, syntax checks, and dry runs.
The chain still fails. The failures are precise and cheap to fix — an exit 126
`Not a directory` at the proof command, a preflight gate that rejects a file
the pipeline wrote one step earlier, a whole-line marker match that the writer
and the reader disagree about. The cost is the loop: one bug per run when the
executor stops on the first failure. Rehearsing the chain before the critical
path turns the loop from a production incident into a review cycle.

## When to Use

Use this skill when one of these conditions applies:

- You author a numbered sequence of step scripts (deploy, cutover, migration,
  promotion) that an operator, an agent executor, or a CI job runs in order,
  with stop-on-first-failure semantics.
- A step uses `git status --porcelain` (or equivalent) as a preflight gate on
  a checkout that other steps of the same pipeline populate with helper files.
- A step sources an environment file, and a later command builds an executable
  path from the same variable prefix (for example `$VAR/bin/python`).
- An idempotency or provenance marker file has a writer and a whole-line
  reader, and either side was edited after the marker was first written.
- An idempotent rerun branch would skip exactly the verification that the
  last fix changed.
- No rehearsal is possible and the first run of the chain is the live run.
  The step scripts were written from a reading of the code, so each flag is a
  guess until a real run proves it.
- A step stops a running component (a daemon, a service, an allocation) and
  then starts its replacement in the same step.
- A pre-stop step or a replacement service reads a credential, connection
  string, or CA bundle path from its process environment, and the invoking
  shell may not have that variable.
- A rollback or restore drill selects an earlier run and its saved manifest as
  input.
- A drill intends to prove behavior for a particular release or manifest
  mismatch.

Do not use this skill for queue-based worker pipelines (a separate skill owns
worker result contracts) or for trust-boundary checkout admission gates (the
clean-checkout skill owns the untracked-files rule).

## Verified Workflow

### Quick Reference

```bash
# Idempotent step skeleton: one shared proof, re-run on every rerun.
marker="$EVIDENCE/40-fix-config.applied"
run_proof() {
    "$DEPLOY_VENV_DIR/bin/python" -c 'import service_modules; assert hasattr(service_modules, "expected_entrypoint")'
}
if [ -f "$marker" ] && grep -qx "STEP $REVISION" "$marker"; then
    run_proof || fail "marker names $REVISION but the proof no longer passes"
    exit 0
fi
# ... do the work ...
printf 'STEP %s\n' "$REVISION" > "$marker"   # same exact line the reader greps
run_proof || fail "the applied change does not pass the proof"
```

```bash
# Name path variables by role. The failure mode is a mid-chain exit 126
# "Not a directory" at the proof, far from the variable definition.
DEPLOY_ENV_FILE="$CHECKOUT/.release-env"     # a file: use with . or source
DEPLOY_VENV_DIR="$CHECKOUT/.venv"            # a directory: holds bin/
"$DEPLOY_VENV_DIR/bin/python" ...            # never "$DEPLOY_ENV_FILE/bin/python"
```

```bash
# Executor rehearsal contract (agent or human):
# run the steps in order from the earliest clean state; stop on the first
# failure; report the exact failing check and the artifact that triggered
# it; never edit a script without asking the owner.
```

```bash
# Stop-then-start credential check (before the stop):
# 1. Read the live process start command or start script. Find the real source
#    of each credential environment input the replacement or a pre-stop typed
#    command reads.
# 2. Verify the source by key name, owner, and mode only. Do not print values.
# 3. Pass each required value explicitly to the child. Fail with a clear
#    message before the stop when a source is missing or incomplete.
```

### Detailed Steps

1. **Rehearse the full chain in order against real predecessor artifacts.**
   Start from the earliest clean state and run every step, in order, with the
   same guards production will use. Isolated per-step validation cannot
   observe a contract that only exists between two steps. When a fresh-context
   executor (agent or operator) is available, give it stop-on-first-failure
   and ask-before-edit rules: each run then returns one precise bug report —
   the failing check and the artifact that triggered it — instead of a patched
   script with unknown side effects. Fix gates and contracts at the helper
   side, then rerun.

2. **Keep one proof function shared by the apply branch and the already-done
   branch, and run it on every rerun.** An idempotency marker says "the work
   was done". It does not say "the current verification passes" — a later fix
   can change the verification itself (for example a corrected interpreter
   path) while the marker stays. A cheap import or version proof costs
   seconds. Run it before `exit 0` in the already-done branch.

3. **Name path variables by role, and resolve executables explicitly.** A
   variable that holds a sourced file path and a variable that holds a tool
   directory are different roles. `$DEPLOY_ENV_FILE/bin/python` fails with
   exit 126 `Not a directory` at the first command that builds a path from
   the wrong role — typically the proof step, far from the assignment. A
   `_FILE` / `_DIR` naming convention makes the misuse visible in review.

4. **Give each marker writer and reader one exact line contract.** Write and
   read the full line with the same format on both sides — for example the
   writer prints `STEP <revision>`, the reader greps whole-line for
   `STEP <revision>`. After any edit to either side, prove the pair together
   against a real marker file, not a handwritten sample. For markers read
   back through an external store (release bodies, issue comments), also
   apply the CRLF rule from the sibling marker-matching skill.

5. **Fix preflight-gate failures with the canonical checkout rule, not with
   status suppression.** When a step's clean-tree preflight rejects a helper
   file the pipeline itself wrote (an env file, a log, a token marker), put
   the helper outside the checkout or under an ignore rule — for a detached
   worktree, `git/info/exclude` works without touching the repository's
   shared `.gitignore`. Do not relax the gate to `--untracked-files=no`:
   that hides arbitrary ambient content from every later consumer, exactly as
   the clean-checkout skill records as a failed approach.

6. **Preserve the evidence loop.** Keep each run's log, the executor's
   report, and the failing line. The one-bug-per-run pattern only converges
   when each fix is verified by a rerun, not by re-reading the script.

7. **Without a rehearsal, check the chain statically before the first live run.**
   Do these checks for every step, in order, and fix each defect before any
   step runs:
   - Compare every flag with the usage text of the real step script and with
     the signature of the command it calls. A flag that the author inferred
     is a guess. An option can belong to the sub-command and not to the
     parent command: placed before the sub-command, it is silently ignored.
     A flag can also change which object the command acts on (an option that
     names a prior object can make the command derive the target from the
     prior object). Read how the command resolves its target.
   - For every path that a step builds, test the exact file that will be
     executed, not its parent directory. Include paths that the called tool
     writes into a launcher or unit file.
   - Run the read-only steps (observe, verify, preflight) first. A step that
     fails before it changes anything costs one rerun. Put every
     state-changing step after them.
   - Give every command a run environment that names its tools by explicit
     path. A clean environment (a scheduler step, a service shell) has a
     different search path from the author's shell.

8. **For a rollback drill, prove the scenario and the exact saved input before
   the first mutation.** Bind the candidate manifest to the run by the required
   digest. Compare the active, candidate, and saved identities with the relation
   that the drill claims to exercise. Saved material and a completed cutover do
   not prove a release mismatch: the three identities can be equal. Select a
   different real run or revise the drill when the relation is absent. Do not
   edit a digest-bound manifest to manufacture the relation.
   Then load each exact manifest that later status, plan, activation, or restart
   commands will consume through the deployed read-only path of its consumer. A
   weaker reader is not a substitute for the guard that execution uses. A
   matching digest proves byte identity, not that the current reader accepts the
   content. Saved fields can become invalid when the filesystem changes after
   capture; for example, a recorded directory can become a symbolic link that a
   canonical-path guard refuses. Existence and executable-bit checks do not cover
   that reader contract. A read-only refusal
   blocks confirmation, activation, stop, and start. Do not bypass the guard,
   relax path validation, or substitute a different manifest. Record the failure
   as a blocked drill and capture the unchanged live state.

9. **A stop-then-start step proves the replacement can start before it stops
   anything.** Before the stop, check that the replacement launch target
   exists and is executable, and that its configuration file is readable.
   Refuse before any change when a check fails, and name the correct input.
   If the tool you call cannot do this check, run it in the wrapper. Keep the
   restart command of the previous version ready: if the replacement does
   not come up, start the previous one at once, then diagnose. Do not trust a
   message such as "the new process keeps running for diagnosis"; list the
   processes.

10. **A stop-then-start step also proves that the replacement receives every
    credential environment input it reads.** A typed command or a service can
    read a database connection string, token, or CA bundle path from its process
    environment and not from a configuration file. Read the start command or
    start script of the live process to find the source of each such value. Do
    not assume that the invoking shell has it. Do not assume that a standard
    owner-only credentials file contains it: that file can exist with the
    correct mode and hold other fields only. Verify the source by key name,
    owner, and mode only. Never print the value. Pass each required value
    explicitly to the replacement child. Fail with a clear message before the
    stop when a source is missing or incomplete. Apply the same check to a
    pre-stop command that runs under the new context and reads a credential
    from its environment.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Review and syntax-check each step in isolation | Every step passed shellcheck and a solo read-through before the chain ran | The first executor run still failed three times, one bug per run, each on an artifact of a prior step | Cross-step contract bugs are invisible to per-step validation; rehearse the chain |
| Already-done branch exits without re-verification | The idempotent branch found the marker and exited 0 after the proof's interpreter path had been fixed | A rerun then succeeded without ever executing the fixed proof; the marker predated the fix | Run cheap proofs on every rerun; share one proof function across both branches |
| One variable for two path roles | A single prefix variable held the sourced env file and was also expanded as `$VAR/bin/python` | Exit 126 `Not a directory` surfaced at the proof command, three steps away from the assignment | Name variables by role (`_FILE` vs `_DIR`) and resolve executables explicitly |
| Bare whole-line marker grep after a format edit | The writer was changed to stamp `KEY <revision>` for provenance; the reader still grepped the bare revision | Every rerun took the re-apply branch and failed on the by-design-dirty tree | Writer and reader share one exact line contract; test the pair against a real marker after edits |
| Step flags written from a reading of the code, never run | A runbook wrapper was written for a live release with no rehearsal, and each flag came from the author's reading of the step scripts | Four defects stopped the live run: a bare tool name that a clean scheduler step could not find, a launcher target that did not exist, a prior-object option that made the command derive the old target, and an option placed before the sub-command that the command ignored | Check each flag, option position, and path statically against the real usage text and signature before the first live step |
| Pass a tree root where the launcher needs the tool directory | A start-and-replace step was given the root of a staged tree. The tool wrote a launcher that executes `<root>/bin/tool`, but the tool lives in `<root>/.venv/bin` | The tool stopped the live daemon first, then the launcher failed at once. No replacement process was created, and the control function stayed down about seven minutes while the data path kept serving | Test the exact exec target before the stop. Keep the previous-version start command ready |
| Treat saved material and a digest match as rollback-drill readiness | A drill selected a real completed run, matched its candidate manifest digest, and verified the saved executable. The planned scenario was a release mismatch | Active, candidate, and saved identities were equal. The deployed reader also refused a recorded artifact path because later filesystem drift made it fail canonical-path validation. The read-only plan never reached its guard decision | Compare scenario identities and load the exact saved input through the deployed read path. Stop before mutation on either failure |
| Relax the clean-tree preflight to ignore untracked files | Suppressing untracked output made the pipeline's own helper file stop blocking the step | The same flag also hides arbitrary ambient executables and configuration from every later consumer of the checkout | Keep the untracked-files=all gate for trust boundaries; move or ignore the helper instead (see the clean-checkout skill) |
| Rely on the invoking shell to supply a database credential to a pre-stop command | Ran the migration step with only the root path set and expected the connection string from the ambient environment | The invoking shell did not carry it. The live service got the value from its own start script, which read an owner-only bridge file. The standard credentials file existed and held other fields only. A regular-expression rewrite of its connection-string line had matched no line and still reported success. The command reads only its process environment | Find the real source from the live process start script. Verify key names and mode only. Pass the value explicitly to the child and fail before the stop when it is absent |
| Launch the replacement service without the credential variables that the old process had | The planned bounce step started the new service with its source path and context only | The new code reads the connection string from the process environment for each authenticated request. The service would start and refuse every request after the old process had already stopped | Include every credential environment input in the replacement preflight. Prove that the value reaches the child before the old process stops |
| Open the owner-only credentials file to see which fields it contains | Read the file directly into the session output | The file held live credential values, and the read copied them into the session transcript and logs | Report owner, mode, and key names only. Extract the names without printing the values |

## Results & Parameters

- Executor-loop cost observed: three runs, three fixed bugs, zero production
  side effects, because the executor's rules (ordered, stop-first, ask-before-
  edit) made every failure a report instead of a silent workaround.
- The whole loop ran read-only relative to production: buy this safety by
  rehearsing only the steps that cannot mutate live state, and hold every
  operator-bound step behind a separate readiness gate.
- Rollback-drill readiness includes the candidate digest, the intended identity
  relation, and a successful read-only load of the exact saved input. A failed
  identity or load check yields a blocked result and no mutation receipt.
- Stop-then-start credential readiness includes each credential environment
  input that the replacement or a pre-stop command reads. Find its source from
  the live process start script, verify the key name and owner-only mode
  without printing the value, and pass it explicitly before the stop.
- Observed cost of skipping the static check on a live run with no rehearsal:
  four defects, one rerun each. Three stopped a step before any change. The
  fourth stopped a running daemon and left no replacement, so the control
  function was down about seven minutes. The data path was not affected.
- Marker format examples that satisfy the contract: `STEP <full-revision>`,
  `P <full-revision>` — a key prefix documents provenance and keeps the
  whole-line grep unambiguous.

## References

- [automation-clean-checkout-intermediate-artifacts](automation-clean-checkout-intermediate-artifacts.md) — the canonical untracked-files rule for checkout gates; this skill defers to it for every preflight fix.
- [ci-release-guard-crlf-marker-matching](ci-release-guard-crlf-marker-matching.md) — the sibling marker-contract rule for text read back through external stores (CR normalization); this skill covers locally written markers whose format was edited on one side.
- [deployed-version-runbook-goal-feasibility](deployed-version-runbook-goal-feasibility.md) — the complementary check that the runbook's terminal goal is reachable on the deployed version at all.
- [content-addressed-bundle-preserve-bound-manifest](content-addressed-bundle-preserve-bound-manifest.md) — keep a manifest bound by an earlier receipt byte-identical; this entry covers the separate readiness checks for a drill that consumes such a manifest.
- [image-launcher-absolute-path-preflight](image-launcher-absolute-path-preflight.md) — identity does not prove the required content or path; this entry covers a saved manifest and the release identities that select a drill scenario.
