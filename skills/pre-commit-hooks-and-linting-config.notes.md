# Pre-commit Hooks and Linting Configuration — Case Notes

These notes retain repository-specific evidence from version 2.6.0. The complete
v2.6.0 retrievable file is archived once in the
[history file](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/pre-commit-hooks-and-linting-config.history).

## Case Index

| Case | Source | Status | Retained lesson |
| --- | --- | --- | --- |
| Consolidated lint corpus | [Archived 53-skill cross-project corpus](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/pre-commit-hooks-and-linting-config.history) | verified-ci overall | Pre-commit is the common local/CI entry point |
| Ruff format false green | Hephaestus [PR #707](https://github.com/HomericIntelligence/Hephaestus/pull/707) / [PR #913](https://github.com/HomericIntelligence/Hephaestus/pull/913) | verified-ci | `ruff check` and `ruff format` are separate gates |
| Dual lint/pre-commit red | Hephaestus [PR #1058](https://github.com/HomericIntelligence/Hephaestus/pull/1058), [issue #814](https://github.com/HomericIntelligence/Hephaestus/issues/814) | verified-local | One formatter drift can fail two jobs |
| TOML and locked Ruff parity | [Archived Inference Service PR #157 evidence](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/pre-commit-hooks-and-linting-config.history) | verified-ci | Parse TOML and pin Ruff hook to lockfile version |
| Full PR-diff scope | [Odyssey PR #5453](https://github.com/HomericIntelligence/Odyssey/pull/5453) | verified-ci | Per-file checks missed delegated Mojo files; run from merge base |
| Cross-editor baseline | [Scylla PR #1556](https://github.com/HomericIntelligence/Scylla/pull/1556), audit S13 | verified-ci | Add a root `.editorconfig` with file-specific whitespace rules |
| Review scope for forced churn | Hephaestus [PR #1019](https://github.com/HomericIntelligence/Hephaestus/pull/1019), [issue #1017](https://github.com/HomericIntelligence/Hephaestus/issues/1017), review on [PR #1015](https://github.com/HomericIntelligence/Hephaestus/pull/1015) | verified-ci | Tool-required formatting is not unrelated scope creep |
| Commit-message stage | [Mnemosyne closed PR #2353](https://github.com/HomericIntelligence/Mnemosyne/pull/2353) | verified-ci | Install and invoke `commit-msg`; `--all-files` does not cover it |
| Bandit target ownership | [Telemachy issue #157](https://github.com/HomericIntelligence/Telemachy/issues/157) | verified-local | Directory scan plus INI requires `pass_filenames: false` |
| Pixi policy checker | Hephaestus [issue #1550](https://github.com/HomericIntelligence/Hephaestus/issues/1550) / [PR #1586](https://github.com/HomericIntelligence/Hephaestus/pull/1586) | verified-precommit | Anchor task regexes, ignore comments, and wire before claiming enforcement |
| Hook abort mistaken for signing failure | [Archived Hephaestus session evidence](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/pre-commit-hooks-and-linting-config.history) | verified-precommit | Prove `HEAD` advanced before debugging the displayed parent signature |
| No-skip required gate | [Odyssey PR #5584](https://github.com/HomericIntelligence/Odyssey/pull/5584) | verified-ci | Advisory `SKIP=mojo-format` passed while a separate required fail-fast step failed; exact no-skip run went green after formatting |
| Duplicate markdownlint job planning | [Hephaestus issue #1199](https://github.com/HomericIntelligence/Hephaestus/issues/1199) | partially verified planning only | Check required contexts, new file scope, and docs before deletion; implementation was pending at capture |
| mypy sees untracked staged-work companion | Hephaestus [PR #670](https://github.com/HomericIntelligence/Hephaestus/pull/670), [issue #615](https://github.com/HomericIntelligence/Hephaestus/issues/615) / [issue #616](https://github.com/HomericIntelligence/Hephaestus/issues/616) | verified-ci | Keep multi-commit work outside the tree until its implementation commit exists |
| Stray prompt artifact | [Hephaestus PR #657](https://github.com/HomericIntelligence/Hephaestus/pull/657) | verified-ci | Remove accidental prompt files and add a narrow ignore |

## Project-Specific Parameters

- Inference Service PR #157 aligned `ruff-pre-commit` with locked Ruff `v0.15.17`.
  The version is case evidence, not a current universal recommendation.
- ProjectTelemachy issue #157 used Bandit's `.bandit` targets with recursive scan
  and `pass_filenames: false`; the trigger regex still limited when it ran.
- ProjectHephaestus issue #1550 / PR #1586 distinguished a task value beginning
  with `pip-audit` from the dependency key/value `pip-audit = ">=2.7,<3"`, and
  removed documentation-comment matches before counting `--ignore-vuln` flags.
- ProjectOdyssey PR #5584 required `pixi run mojo format <files>` followed by the
  full no-skip pre-commit suite; fixing only the first fail-fast files risked a
  second round.

## Configuration Fragments Retained as Cases

Use generated-file exclusion, not lint-only per-file ignores, when Ruff formatting
must also skip a file:

```toml
[tool.ruff]
line-length = 100
target-version = "py310"
exclude = ["package/_version.py"]

[tool.ruff.lint.per-file-ignores]
"tests/**" = ["S101", "D102", "D107"]
```

A minimal cross-editor contract:

```ini
root = true

[*]
end_of_line = lf
insert_final_newline = true
charset = utf-8
trim_trailing_whitespace = true

[*.py]
indent_style = space
indent_size = 4

[Makefile]
indent_style = tab
```

Tool thresholds remain repository decisions. An observed Bandit configuration
used medium-or-higher findings to suppress low-noise B404/B603/B607 without
disabling security scanning. Every ignore still requires a reason.

## Semantic Audit for v3.0.0

The compaction retained all material triggers, flags, and failure modes from
v2.6.0:

- exact hook revisions; Pixi environment selection; TOML parsing; Ruff check/
  format separation; mypy explicit package bases; full-diff and all-file scope;
- hook-stage installation, `commit-msg` invocation, generated-lock staging,
  directory scanner `pass_filenames: false`, Bandit severity, pip-audit regex and
  comment scoping, exclusion load-bearing checks, and required-context review;
- formatter mutation, `SKIP=` false greens, system executable shadowing,
  untracked-file visibility, aborted commits masquerading as signature failures,
  and markdownlint MD060's incomplete auto-fix;
- named failed approaches, no-suppression policy, copy-ready configuration, and
  explicit verification boundaries.

Repeated hook/reference blocks, long transcripts, exact one-off paths, and
duplicate examples moved here or remain in history. The partially verified
ProjectHephaestus #1199 planning case remains explicitly unverified for
implementation; no evidence was upgraded.

## Amendment Evidence for v3.1.0

An observed configuration installed the `pre-commit` and `commit-msg` hook types.
Hooks without `stages:` ran under both types, so the full non-message hook suite
ran again during commit. Adding `stages: [pre-commit]` limited those hooks to
the `pre-commit` type.

Pre-commit did not use `node` and `npm` from a directory under the user home
directory. It fell back to nodeenv. The nodeenv default selected a prerelease
version (`27.0.0-alpha.0.4.0`) and failed with
`ValueError: invalid literal for int() with base 10: '0-alpha'`. A supported
`node` and `npm` placed on `PATH` from a directory outside the home directory
let the hook install and run.

## Amendment Evidence for v3.2.0

An installed repository hook ran a broad test hook. A temporary Git fixture
spawned Git commands with an inherited environment. The outer hook had exported
repository selectors, a temporary index, and a hook configuration. Fixture
`git add` and `git commit` used the real repository index, and the outer hook
ran inside the fixture directory without its configuration file. Fixture
`git config` also wrote the real repository-local author identity. A later
commit inherited that test identity.

The repair made the fixture helper use a finite child environment without Git
repository selectors or command-scoped configuration. Each fixture Git command
used the fixture directory as `cwd`, disabled GPG signing and hooks with
repository-local `-c` options, and had a bounded timeout. The focused tests
passed normally and with the outer hook's Git variables reproduced. Hook-created
index, worktree, and local-configuration changes were removed; the
configuration was restored to the user default. A signed commit ran the
installed hooks successfully.

### Plan-command scope gap

A hosted required-checks run failed at the reviewed head after the plan's
verification commands passed. The plan list covered changed-path format and
lint, type checking of the changed package paths only, and the changed test
files. The required `lint` job ran the repository pre-commit hooks, and a
separate required security job ran a low-severity SAST baseline check.

Three deterministic failures came from the scope difference:

- The whole-tree type-check hook covered the package, scripts, and tests
  directories. A new test read an attribute from a union return type whose
  other members had no such attribute. The focused type check passed because
  it did not include the tests directory.
- The fast-test hook collected the whole test tree. A module-level assertion
  in a routing-property test failed at collection because a new route reason
  was absent from the test's reason-budget map.
- A new subprocess import, used only for a type annotation, added one
  low-severity SAST finding. The pre-commit SAST hook ran at medium severity
  and passed. The required job compared low-severity counts with a reviewed
  baseline file and failed on the increase.

All three failures were reproduced locally at the same head. The full
whole-tree type command returned the same two union-attribute errors and the
same checked-file count as the hosted run. A collection-only pytest run on the
registry test returned the same import-time assertion. A targeted SAST run on
the new module reported the same low-severity finding.

Decisions retained in the main skill: compare a plan command with the exact
hook and required-job commands on paths, selectors, and thresholds; extend
registry enumerations and reviewed baselines in the same change that adds a
name or import; and reproduce each failed required job with the exact command
before reporting it.
