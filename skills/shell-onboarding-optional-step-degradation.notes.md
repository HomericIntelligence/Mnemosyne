# Supporting evidence: shell onboarding optional step degradation

Privacy-safe session detail for `shell-onboarding-optional-step-degradation`.
Source session: 2026-10-31. Repository, harness, and issue identifiers are
withheld.

## Source context

A repository onboarding shell script proves a valid credential and then prints
a mandatory success banner. An optional step was added after the mandatory
checks: it detects installed agent harnesses, reports which already have
support, asks one yes/no question per detected unconfigured harness when a
terminal is available, delegates to a sibling `setup-<name>.sh` installer
beside the main script, and re-checks the installed marker. The step must not
change the mandatory key-governed exit status.

## Plan and review evidence

The embedded plan went through two review rounds:

- Round 1 was rejected with three blocking findings: (1) the handoff did not
  specify how each sibling receives the validated lane (a sibling ignored the
  exported root, another used environment → client command → prompt fallback,
  and menu-driven siblings would read a second menu); (2) the insertion point
  was ambiguous and a literal reading ("after credential validation") ran
  before a fresh credential existed; (3) the exit-code behavior for a failed
  interactive step was unspecified.
- The revision pinned the per-sibling forwarding contract (flags for the
  flag-based sibling, environment plus piped menu selection for the menu-based
  siblings), the insertion point after the mandatory validation step and before
  the success banner, and "the optional step never changes the key-governed
  exit code; a failure warns with the manual command".
- Round 2 returned GO with four residual items adopted: sibling trust failure
  warns and never exits 2; the piped menu selection is named for each
  menu-driven sibling; the flag-based sibling receives both explicit flags;
  the acceptance check includes a failing stub sibling that still exits 0.

## Verification receipts

- Syntax: `bash -n` on the changed script passed.
- Option parse: a bogus option returned exit 2.
- Functional check harness ran four scenarios and passed:
  1. Interactive (pty) run offers each detected unconfigured target, and the
     stub sibling records the exact forwarded arguments, environment, and
     stdin contract.
  2. Rerun after the stub installs the marker reports "already configured" and
     does not invoke the sibling.
  3. Non-interactive run in a new session with stdin from `/dev/null` prompts
     for nothing.
  4. The bypass flag skips the step and changes nothing.
- A failing stub sibling leaves the parent exit status unchanged.

## Disposition and boundary against neighbors

Disposition `create`. Duplicate analysis against the corpus (helper-listed main
skills, then full-text search for onboarding, optional step, manual hint,
sibling installer, exit status, and trust checks) and open pull requests at
write time:

- `shell-tty-interactivity-verification` (+ notes): interactivity detection by
  subshell open of `/dev/tty` and pty/`setsid` verification. This entry links
  to it for the prompt gate and verification mechanics. Its own intent is the
  optional step's state model, failure isolation, trust policy, and
  degradation.
- `bash-noninteractive-installer-wrapper` (+ notes): removes the controlling
  terminal for an unattended upstream installer and re-detects installed state
  after a cancel-path exit 0. That entry is referenced for the post-run check.
  It does not cover optional-step exit-status isolation or sibling degradation.
- `optional-cli-dependency-layered-degradation`: an optional system binary is
  absent in a CI validation gate, with Python/shell preflight and SKIP
  semantics. Different trigger (CI gate) and different outcome (skip vs. warn
  with a manual command).
- `installer-permission-default-preserve-existing`: opt-in permission default
  preservation in an installer. Adjacent installer domain, different decision.
- `duplicate-implementation-first-merge-wins`,
  `shared-repo-interruption-yield-to-peer-pr`,
  `mid-drive-peer-completion-audit`: peer-lane coordination. Not related to
  the onboarding step design.

Open pull requests at write time: 88 open; no open PR changed a related intent
or target file (filtered titles and changed `skills/*.md` paths).

Freshness limit: the resolved knowledge checkout could not be refreshed by the
helper because the local checkout had one unpushed commit ahead of upstream.
The delivery base was the synchronized upstream default-branch commit verified
by API and by `origin/main`; the unpushed local commit was left untouched.

## Probe limitations

- The stub-based functional checks verify the forwarding contract of the
  siblings at that time. A later change to a sibling's flags or menu contract
  requires a re-check of the pinned invocation.
- The verification used a script-level check harness; no repository test suite
  covered the onboarding script.
