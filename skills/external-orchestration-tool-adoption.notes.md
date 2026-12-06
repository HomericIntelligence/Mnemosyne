# Notes: External Orchestration Tool Adoption

Supporting detail for the main entry. Generalized; no internal paths, names, or identifiers.

## Evaluation evidence (preparation only; no run was executed)

- A public multi-agent orchestration tool was assessed for a private Python/uv-based infrastructure repository.
- The tool's pipeline is goal-driven: a goal document defines what to build; the orchestrator decomposes it into tasks; doer/reviewer pairs work in per-task worktrees; completed work merges into an integration branch.
- The tool's input contract is a goal document. There is no tracker bridge: no issue-to-task import, no `gh issue` consumption. Tracker issues must be converted into goal documents first.
- The tool's release train has moved well past the older "even wave" era that the evaluation started from. Treat the older release line as history, not a current target; check the current release before writing the plan.
- The tool's worktree setup auto-detection covers package.json-style layouts. A Python/uv layout gets no automatic install in each worktree. Pass an explicit post-worktree setup command (for example an environment-sync command), or confirm dependencies are not needed.
- The tool writes machine-global state (contracts, skill symlinks, instruction paths, hooks) and repo-local state (a state directory, frozen config, guardrails, invariants, hook files, a worktree area). Record both halves before running.
- A repository that gitignores the settings/hook files means those files will not propagate to other checkouts or CI. Decide explicitly whether this is acceptable; do not assume it propagates.
- The tool enforces its own contract, not the repository's stated policy. A repository's own rules (worktree isolation, no file locks on shared storage, no ambient run-configuration environment variables, writing standard, git operations, sign-off and PR rules) must be copied into the tool's guardrails explicitly, or the run will not respect them.
- One active goal per repository. A batch of tracker issues requires one goal document per issue or an explicit batch decision.
- Publishing commits and opening pull requests are operator-owned steps. The tool never publishes.
