# Notes: agent-chat-approval-question-vs-tool-permission

## Model-specific prompt evidence

- A live OpenCode v2.3.2 session with a Kimi-family model produced routine Git confirmation
  questions even though project instructions authorized the work and the effective permission
  rules allowed ordinary shell operations.
- The effective build agent had no custom `system` value. Its model selection therefore supplied
  the provider base prompt. No configured launcher, project instruction, global instruction, or
  installed plugin supplied the wording.
- An exact wording match identified the public upstream file
  `packages/core/src/plugin/system-prompt/kimi.txt`. The file is the model-specific base prompt,
  not a repository instruction or a tool permission rule.
- OpenCode V2's agent documentation states that a non-empty `agents.<id>.system` value replaces the
  provider base prompt. Project instructions remain appended. This makes a custom system prompt
  the supported repair layer; another instruction file cannot reliably replace the built-in rule.
- A public upstream discussion of the same rule reported that the behavior was intentional and
  recommended a custom agent prompt. No replacement was applied in the observed session, so this
  amendment does not claim a measured behavior change.

## Corpus and provenance

- Read-only discovery used validated local revision
  `5967e6fd983a8476431f3c3fa3720f7d2eab3d46`. The helper could not refresh it because the local
  revision was not an ancestor of upstream `main`.
- Duplicate and open-pull-request checks were repeated at delivery-base revision
  `c0ad8155c4ae0cb84e2d1ec6de05f1f9c50f19d6`. No open pull request targeted the canonical entry.
- The selected entry had the same approval-classification intent but lacked model-specific prompt
  attribution and replacement guidance. This supplied the material amendment.
- The initial and current versions were inspected at commits
  `45d162aa2a5f03f3cec35369ce13e89651210790` and
  `a1b39bd56effc61d84217894b6063061968c4af1`. Their content contained no secret, credential,
  regulated record, or known erasure target.

## Privacy

Local paths, repository names, session identifiers, account identifiers, and organization-specific
configuration were removed. The evidence retains only public product and model-family names,
public documentation, the public upstream prompt path, and the generalized diagnostic sequence.
