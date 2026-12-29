---
name: shell-onboarding-optional-step-degradation
description: "Add or review an optional per-target setup step in a shell onboarding script so it prompts only with a controlling terminal, skips already-configured targets, and warns with the exact manual command instead of changing the script's mandatory exit status when a sibling installer is absent, untrusted, or fails. Use when an enrollment or setup script offers optional integration for detected tools and must stay safe in non-interactive and repeat runs."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [bash, shell, onboarding, setup-script, optional-step, graceful-degradation, exit-status, trust-check, sibling-script, idempotence, detection-probe, manual-hint]
---

# Shell Onboarding Optional Step Degradation

**Supporting cases:** [notes](./shell-onboarding-optional-step-degradation.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Add an optional per-target setup step to a shell onboarding script. The step must not change the mandatory result, must not prompt without a terminal, and must degrade to a printed manual command when an optional installer is absent, untrusted, or fails. |
| **Outcome** | Successful: the step detects each target, skips already-configured targets, prompts only with a controlling terminal, delegates to a trusted sibling installer with the validated values pinned, and prints the exact manual command on each degraded path. The parent script keeps its mandatory exit status in all cases. |

## When to Use

- A shell onboarding, enrollment, or setup script prints a mandatory outcome and also offers optional setup for detected tools, agents, or harnesses.
- You delegate an optional step to sibling installer scripts that sit beside the main script.
- The optional step must not change the exit code that reports the mandatory outcome.
- The script must be safe in non-interactive runs (CI, pipes, download-and-run) and repeat runs.
- A sibling installer can be missing, untrusted, or can fail to install.

## Verified Workflow

### Quick Reference

```bash
# Optional step contract: no exit path inside the step, tolerated status at the call site.
optional_setup_step() {
  ...
  return 0
}
optional_setup_step || true
printf 'ONBOARDING OK\n'
```

- Run the optional step after the mandatory checks that produce the validated state, and before the final success line.
- Detect terminal interactivity by an open of `/dev/tty` in a subshell. Never use `test -r /dev/tty` or `test -c /dev/tty`. See [shell-tty-interactivity-verification](shell-tty-interactivity-verification.md).
- Treat a failed detection probe as "not configured". The step then offers setup. Never report "already installed" from a failed probe.
- Honor the same configuration-home environment overrides (for example `XDG_CONFIG_HOME`) that the installer uses. A custom home with a fixed-path probe causes a false "not configured" result and a new offer on each run.
- On a missing, untrusted, or failing sibling, print the exact manual command and continue.

### Suggested Approach

1. **Decide the state of each target in this order:** not present → report as skipped; present and configured → report "nothing to change" and do not invoke the installer; present and not configured → offer setup. A probe that cannot read its file or marker returns "not configured", so an absent or failed probe never hides the offer.
2. **Use one insertion point.** Put the optional step after the last mandatory step that produces the state the sibling installers need (the saved credential and the validated endpoint or record), and before the final success banner. Both the fresh path and the existing-valid-state path must pass through that point. Earlier placement fails when a sibling requires the record that the mandatory steps write.
3. **Isolate the mandatory exit status.** Give the optional step function no `exit` path. Call it as a visibly tolerated command (for example `optional_setup_step || true`) when a nonzero return or a `set -e` caller could change the result, and keep the mandatory result as the final output and exit status. Do not use a fatal validation helper that calls `exit` inside the optional step.
4. **Gate prompts on a controlling terminal.** Open `/dev/tty` in a subshell per [shell-tty-interactivity-verification](shell-tty-interactivity-verification.md). With no terminal, print the exact manual command instead of prompting. Do not read an answer from stdin when stdin cannot be an interactive answer (for example a download-and-run pipe).
5. **Delegate to sibling installers with the validated values pinned.** Pass the values the main script already validated (root, record path, base URL) through each sibling's published interface: explicit flags, explicit environment, or piped menu selection for menu-driven installers. Do not let a sibling re-derive a default that can differ or prompt for a value that the main script already has.
6. **Trust the sibling as you trust other script inputs, with a non-fatal result.** Check owner and mode (owner in the allowed set and no group or world write). The optional check must return a status so the step can warn and continue. A fatal `exit 2` from the mandatory-input trust check aborts enrollment even when the mandatory result is already valid.
7. **Verify after the run.** Re-check the installed marker after the sibling exits. Do not use the exit status alone: an installer cancel path can exit 0 without installing. See [bash-noninteractive-installer-wrapper](bash-noninteractive-installer-wrapper.md).
8. **Print the exact manual command on every degraded path:** missing sibling, untrusted sibling, non-interactive run, and failed or incomplete installation. Name the sibling path when the file exists.
9. **Add a bypass flag** (for example `--no-<step>`) that parses with the existing option checks, skips detection, and prints that the step was skipped.
10. **Verify both branches with stubs.** Put stub sibling installers in place that record the exact arguments, environment, and stdin they receive. Check: the interactive run (pty) offers and forwards the pinned contract; the answer "no" skips without a run; the rerun reports configured and does not invoke the installer; the non-interactive run (`setsid ... </dev/null`) never prompts; a failing stub still leaves the parent exit status unchanged; the bypass flag skips detection.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | -------------- | --------------- |
| Attempt 1 | Call each sibling installer by name only and let it resolve the endpoint, record, and menu from its defaults. | Sibling installers can ignore the exported record path, use a hardcoded deployment default, or fall back to a prompt when the client command is not on `PATH`. A menu-driven sibling then blocks on a second interactive menu. | Pin the validated values per sibling through its published interface (flags, environment, piped menu input) and assert the exact forwarded arguments, environment, and stdin with stub siblings. |
| Attempt 2 | Put the optional step at the credential-validation step ("after credential validation"). | On a fresh enrollment that step runs before any credential exists. Sibling installers stop when the credential store has no record. Both paths converge only after the later mandatory step. | Place the optional step after the last mandatory step that produces the validated record, before the final success line, so all paths reach it with the record present. |
| Attempt 3 | Apply the mandatory-input trust check (`exit 2` on an untrusted path) to the optional sibling script. | An absent or untrusted optional sibling aborted the run even though the mandatory result was valid and the key was saved. | Make the optional trust check return a status: warn, print the exact manual command, and continue under the mandatory exit status. |
| Attempt 4 | Leave the optional step's failure behavior unspecified and let its result set the exit code. | A sibling failure or a post-install check miss changed the exit status that reports the mandatory outcome. | Give the step no `exit` path, tolerate its status at the call site, and accept only the mandatory exit status. |

## Results & Parameters

### Configuration

```bash
# Per-target loop shape (one target shown).
for t in target_a target_b; do
  if ! target_present "$t"; then
    echo "- $t: not detected - skipped"
    continue
  fi
  if target_configured "$t"; then
    echo "- $t: already configured - nothing to change"
    continue
  fi
  echo "- $t: detected, not configured"
  if [ "$interactive" = 0 ]; then
    manual_hint "$t"
    continue
  fi
  if ! ask_yes "Add support for $t? [y/N] "; then
    continue
  fi
  sibling="$script_dir/setup-$t.sh"
  if [ ! -f "$sibling" ] || ! sibling_trusted "$sibling"; then
    manual_hint "$t"
    continue
  fi
  run_sibling "$t" "$sibling"
  if target_configured "$t"; then
    echo "- $t: support installed"
  else
    echo "  warn: run it yourself with: bash $sibling"
    manual_hint "$t"
  fi
done
```

### Expected Output

- Non-interactive run: a per-target summary line and the exact manual command for each detected unconfigured target; no prompt and no wait on input.
- Interactive run: one yes/no prompt (default no) per detected unconfigured target; "no" prints skipped by choice; "yes" invokes the sibling with the pinned values and reports the post-run state.
- Rerun after a successful install: "already configured - nothing to change"; no sibling invocation.
- Sibling missing, untrusted, or failed: a visible warning plus the exact manual command; the parent still prints its success banner and returns the mandatory exit status.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Repository onboarding script harness (privacy-generalized) | Added an optional per-target setup step to an enrollment script; functional checks used stub siblings and a pty/setsid split | [notes](./shell-onboarding-optional-step-degradation.notes.md) |

## References

- [shell-tty-interactivity-verification](shell-tty-interactivity-verification.md) — interactivity detection by subshell open of `/dev/tty`, and pty/`setsid` verification.
- [bash-noninteractive-installer-wrapper](bash-noninteractive-installer-wrapper.md) — remove the controlling terminal for unattended runs and re-detect installed state after exit 0.
- [installer-permission-default-preserve-existing](installer-permission-default-preserve-existing.md) — an adjacent installer rule: opt-in defaults preserve an existing policy.
- `setsid(1)`, `script(1)`, `stat(1)` manual pages.
