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

## Layer-map evidence (preparation only; no run was executed)

- A public TypeScript agent-orchestration framework was assessed under a proposal to use it instead of an existing repository's development workflow.
- The workflow spans two layers: the agent runtime layer, and the delivery state-machine layer (tracker issues, plan review, worktree isolation, signed commits, pull requests, merge-label gates, cleanup).
- The framework's documented integrations covered model providers, tool servers, memory backends, messaging channels, peer-agent protocols, and trace collectors. None of them connect to an issue tracker, pull requests, or merge gates. The framework could hold the runtime layer only.
- The framework's own guidance lists Python-only teams that want the agent loop in their own process as a case where they should not use it, and its CI covers one platform only while the developers use another.
- The framework's guardrail model is best-effort: a guardrail with no attached check reports as unenforced, and its tool-forging feature can run forged code without approval under its default full-access profile. A strict repository policy must be encoded in approvals and a pre-action authorizer, and the defaults checked.
- The layer map changed the decision from adoption to borrow patterns or a bounded pilot. The repository keeps ownership of the delivery state machine.
- Duplicate check at evaluation time: one open knowledge pull request proposed an external-repository health-evidence entry. Its intent is repository health verification before comparison, with layer classification for feature comparison between repositories. It does not cover the capacity decision for a replacement claim, so it is not a duplicate.
