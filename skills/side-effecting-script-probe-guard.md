---
name: side-effecting-script-probe-guard
description: "Probe the --help or argument-parsing branch of a shell script that has real side effects without starting its main flow. Use when: (1) you must verify help or usage output of a script whose main path enrolls, registers, rotates, or deletes live state, (2) a verification step pipes or feeds the whole script through a shell, (3) a probe meant for the help branch can reach the main flow because the argument vector lacks the branch option, (4) a scratch HOME or TMPDIR makes the probe look safe although the script calls a live service, or (5) an accidental probe run already changed live state."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - bash
  - shell
  - probe
  - side-effects
  - help-flag
  - live-service
  - verification-safety
  - static-inspection
  - stdin-invocation
  - incident-recovery
---

# Guard a Help-Branch Probe of a Side-Effecting Script

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-29 |
| **Objective** | Verify a shell script's help or argument branch without starting its main flow or changing live state. |
| **Outcome** | Operational rule from one live incident. A stdin probe meant for the help branch passed no arguments, passed the script's guards, and started a real enrollment against a live gateway. The probe was stopped during the first wait, the shared key still authenticated, and the incident was recorded. Static reading of the option loop plus explicit branch arguments prevent this run. |

A script's own guards do not make a probe safe. The branch you select decides
whether the main flow can start, and a local sandbox does not bound a network
call.

## When to Use

- A script's main path enrolls, registers, rotates, deletes, or otherwise
  changes live state, and you must verify its `--help` output or argument
  parsing.
- You plan to feed the whole script to a shell through stdin, a copied
  filename, or a sourced path.
- A probe meant for the help or usage branch can reach the main flow because
  the argument vector lacks the branch option.
- A scratch HOME or TMPDIR makes the probe look safe although the script calls
  a live service.
- An accidental probe already changed live state, and you must stop and record
  it.

## Verified Workflow

### Quick Reference

```text
Before the probe:
  Read the script from the start through the option loop.
  List every command before the tested branch: account and HOME guards,
  temp files, log redirect, service calls.
  Confirm the tested branch exits before the first side effect.
  Guards that pass (ordinary account, usable scratch HOME) prove nothing.

Invocation:
  Pass the branch option in every mode:
    bash <copy> --help
    bash -c '. <copy> --help'
    bash -s -- --help < <copy>
  Never feed the script with no arguments to "see the help":
    bash -s < <copy>          # skips the option loop, runs the main flow

Isolation boundary:
  scratch HOME + TMPDIR + umask 077  -> bounds local files only
  live endpoint call (enroll, register, rotate, delete) -> not contained

Safe evidence without a live run:
  source read of the branch order; bash -n; shellcheck;
  help-branch run; stub commands first on PATH in a throwaway sandbox

Live lifecycle run:
  explicit authority + an ordinary account whose key can be rotated
  never a shared production key account (a new key can replace its active key)

After an accidental run:
  stop at the first wait; record the operation identifier, phase, sandbox path,
  and a short key tail (no key values);
  check the shared key authenticates; notify the operator; make no further live runs
```

### Suggested Approach

1. Map the code path before you probe. Read the script from its first line
   through the loop that parses its options. List what runs before the branch
   you intend to test: account and HOME guards, state setup, log redirection,
   temporary files, and service calls. In the source case, the `--help` arm
   printed usage and exited before lane detection and gateway reads. The script
   also refused the operator and root accounts and required a writable HOME;
   the probe ran as an ordinary account with a scratch HOME, so those guards
   passed. Confirm that the tested branch exits before the first side effect.
   Do not infer safety from the presence of guards.
2. Put the branch option in every probe. The help arm runs only when the option
   is in the argument vector. For a stdin invocation, use the separator:
   `bash -s -- --help < script`. A bare `bash -s < script` has no arguments;
   it skips the option loop and runs the main flow after the guards.
3. Cover every invocation mode the script supports with the branch option: an
   executed copy, a sourced run, and a stdin run. A stdin run has no file name,
   so help text that prints the script's own name falls back to the interpreter
   name; use `${BASH_SOURCE[0]:-$0}` in the script when the printed name must
   match the invoked file. Require exit code 0 and the usage text from each
   mode.
4. Use static and stubbed verification for everything else. `bash -n` finds
   syntax errors, source reading proves branch order, and `shellcheck` covers
   the common defects. To execute a side-effecting path without a live effect,
   put stub commands first on PATH in a throwaway sandbox and prove the stub
   runs. Do not rely on the real endpoint being unreachable.
5. Treat a local sandbox as local. A scratch HOME, TMPDIR, and umask 077 keep
   files inside the sandbox. They do not stop a network call. A script that
   contacts a live gateway or service still changes remote state: enrollment,
   registration, credential rotation, or deletion. A scratch directory is not a
   dry run.
6. Run a live lifecycle operation only with authority and the correct account.
   Live acceptance runs belong to an operator and use an ordinary account whose
   key can be rotated. Never run a registration or rotation from a shared
   production or service account: a new key request can replace the key that
   other work depends on. When the authorized account is missing, record the
   evidence gap and do not run the script.
7. Recover an accidental live run as the incident did. Stop the process at the
   first wait or prompt. Record the operation identifier, the phase reached,
   the sandbox path, and a short key tail for evidence only; never record key
   values. Check whether the shared key still authenticates. Notify the
   operator with the recovery options and make no further live runs.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Stdin probe without the branch option | Piped the whole script into `bash -s` to check the help output and supplied no arguments | The option loop was skipped, the account and HOME guards passed, and the script started a real enrollment against the live gateway; it was stopped during the first wait | A probe of an option-driven branch must pass the branch option; first confirm in the source that the branch exits before any side effect |
| Trusted the script's own guards | Ran the probe as an ordinary account with HOME and TMPDIR in a private scratch directory and umask 077, after reading that the script refuses root and operator accounts | Those guards bound local state only; the selected main flow still called the live service, and the sandbox did not contain the network request | Guards and filesystem isolation do not make a branch side-effect free; the branch you select decides whether a live call can start |
| Verified only the documented invocation | Ran `bash <copy> --help` and saw the usage line print the copy name; the sourced and stdin runs printed the interpreter name instead | `$0` is the shell name in a sourced run and absent as a file name in a stdin run | Run every supported invocation mode with the branch option and derive the printed name from `${BASH_SOURCE[0]:-$0}` |

## Results & Parameters

### Configuration

```text
probe of a side-effecting script:
  branch option in every mode   bash <copy> --help
                                bash -c '. <copy> --help'
                                bash -s -- --help < <copy>
  never                         bash -s < <copy>   (no arguments -> main flow)
  static checks                 read branch order; bash -n; shellcheck
  stubbed execution             stub commands first on PATH in a throwaway sandbox
  printed script name           ${BASH_SOURCE[0]:-$0} (stdin falls back to interpreter)
  local isolation               HOME + TMPDIR in a private scratch dir, umask 077
                                (bounds local files only)
  live lifecycle run            explicit authority + ordinary rotatable account
  shared production key account never for register or rotate
accidental live run:
  stop at the first wait; record operation id, phase, sandbox path, key tail
  (no key values); check the shared key authenticates; notify the operator;
  no further live runs
```

### Expected Output

- Each help probe passes the branch option and exits from the help branch with
  code 0 and the usage text.
- The source read shows that the tested branch runs before the first side
  effect; no probe reaches the main flow.
- A side-effecting change carries static and stubbed evidence; live evidence
  belongs to the operator.
- An accidental run produces an incident record with the operation identifier,
  the shared-key re-check result, and operator notification.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| Cluster onboarding automation (privacy-generalized) | A help-output probe over stdin was meant for the usage branch but passed no arguments; the script started a real enrollment against the live gateway and was stopped during the first wait. The shared key still authenticated and the incident was recorded. | [notes](side-effecting-script-probe-guard.notes.md) |

## References

- [shell-tty-interactivity-verification](shell-tty-interactivity-verification.md) — functional verification of alternate shell-script branches under controlled terminal and stdin conditions.
- [destructive-reset-requires-explicit-rejection](destructive-reset-requires-explicit-rejection.md) — guard rules for onboarding and credential-repair automation.
- [comet-live-readonly-release-status-probe](comet-live-readonly-release-status-probe.md) — the read-only discipline for live probes against a deployment.
- [bash-noninteractive-installer-wrapper](bash-noninteractive-installer-wrapper.md) — running an interactive installer under a controlled wrapper.
