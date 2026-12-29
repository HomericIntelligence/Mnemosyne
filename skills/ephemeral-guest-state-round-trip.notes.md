# Notes: Ephemeral Guest State Round Trip

Supporting evidence for the main entry. Environment-specific identifiers are generalized.

## Source evidence

A review of an isolated-agent execution path found that its success path parsed the provider result
and immediately destroyed the guest. It did not reconcile guest edits into the host worktree or
export the session record. A later resume therefore had no durable state to import.

The staged worktree also contained linked-worktree control records and private configuration with
host-absolute paths. Copying those values unchanged made the guest refer to host-only locations.
The correction translated only the staged pointers and excluded unrelated linked worktrees.

The corrected lifecycle used a pre-launch host snapshot for three-way reconciliation. It preserved
host-only changes, rejected conflicting edits, reconciled before session export, and retained the
guest when reconciliation failed. A resume imported the durable record before guest preparation.

## Verification boundary

Local hermetic adapter and runtime tests passed after the corrections. The exercised behavior was:

- guest content, creation, deletion, and executable-mode changes reached the host without copying
  guest control metadata;
- host-only changes survived, and a same-path host/guest conflict preserved both versions;
- a first guest was destroyed after successful reconciliation and export, then a fresh guest with a
  different identity required the imported record and resumed the same session;
- injected reconciliation failure retained the guest edits and session record while leaving the
  durable session store without the advanced record;
- staged linked-worktree and private-configuration paths contained guest locations rather than
  host-absolute values.

The tests used filesystem fixtures and a simulated adapter. They did not exercise a live isolation
provider, a live model provider, or a production resume. The lesson is therefore verified-local,
not a claim of live end-to-end validation.

## Disposition boundary

This case adds a required-resume branch to ephemeral execution guidance. It differs from a design
that disables resume and sends full context with each request. It also differs from read-only input
staging, where the host worktree intentionally remains unchanged and only evidence returns.
