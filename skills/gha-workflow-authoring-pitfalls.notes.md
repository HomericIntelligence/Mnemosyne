# GitHub Actions Workflow-Authoring Notes

Supporting cases for
[`gha-workflow-authoring-pitfalls.md`](gha-workflow-authoring-pitfalls.md).

## Case Index

| Case | Source | Verification | Material result |
| --- | --- | --- | --- |
| Invalid slash job IDs | [Immutable source](https://github.com/HomericIntelligence/Mnemosyne/blob/af4676cc2c54565a41c1e196ad964cf8ccc51e5b/skills/gha-workflow-authoring-pitfalls.md) | verified-local | Hyphenated IDs restored job discovery while preserving slash display names |
| Composite description expression | [Immutable source](https://github.com/HomericIntelligence/Mnemosyne/blob/af4676cc2c54565a41c1e196ad964cf8ccc51e5b/skills/gha-workflow-authoring-pitfalls.md) | verified-local | Plain placeholder avoided metadata expression evaluation |
| Workflow run-block injection | [Immutable source](https://github.com/HomericIntelligence/Mnemosyne/blob/af4676cc2c54565a41c1e196ad964cf8ccc51e5b/skills/gha-workflow-authoring-pitfalls.md) | verified-local | Env-var lift passed security hook and kept shell syntax fixed |
| PR creation permission boundary | [Immutable source](https://github.com/HomericIntelligence/Mnemosyne/blob/af4676cc2c54565a41c1e196ad964cf8ccc51e5b/skills/gha-workflow-authoring-pitfalls.md) | mixed | Repository inspection was verified; organization toggle or alternate credential required external authority |
| Pull-request event fan-out | [Immutable source](https://github.com/HomericIntelligence/Mnemosyne/blob/af4676cc2c54565a41c1e196ad964cf8ccc51e5b/skills/gha-workflow-authoring-pitfalls.md) | verified-local | Split convergence events from expensive workflow-wide CI triggers |
| Dual-trigger reusable workflow | [Immutable source](https://github.com/HomericIntelligence/Mnemosyne/blob/af4676cc2c54565a41c1e196ad964cf8ccc51e5b/skills/gha-workflow-authoring-pitfalls.md) | verified-local | Required typed identifier and one normalized validated job |
| Secret-like job output skipped | Live GitHub Actions run | verified-ci | Producer passed; output omitted as secret-bearing; dependent matrix job skipped |

## Evidence Detail

The superseded source includes exact workflow fragments, repository settings responses, and
platform-comment templates. The compact main keeps the behavior-changing syntax and policy choices;
target repositories must supply their current event, permission, and concurrency context.

The PR-creation case crosses an organization-admin boundary. Detection and repository-level behavior
were observed, but enabling an organization capability or provisioning an App/token is not implied by
the local verification status.

Secret-like matrix payload: a preflight job emitted serialized component commands through
`$GITHUB_OUTPUT`. One command contained a token-like environment assignment. GitHub logged that it
would skip the output because it may contain a secret. The producer job still succeeded, the output
was absent, and the `needs`-based matrix build job was skipped. Moving the command to a repository
script and keeping only the script reference in the output restored the matrix.

## Provenance

- Superseded main SHA-256: `32a43f3090e15d0f0040ba159caeb79e0842dd5e2ab168e18900b2a31e8b5698`
- Issue #3335 base: `af4676cc2c54565a41c1e196ad964cf8ccc51e5b`
- Old/new version: `1.4.0` → `2.0.0`
- Job-output masking case added in `2.1.0` from live CI evidence

## Artifact read after deploy (2.2.0)

A documentation publication workflow recorded evidence after its hosted static-site deployment. The
evidence step read the build artifact through the API and failed in some runs with one generic error
line. A local rerun of its checks, with the CLI as the API transport, passed every check up to the
artifact read, which returned 404. The deploy action's source does not delete artifacts.

The first explanation said that only deploying runs lost the artifact. A reviewer disproved it: some
non-deploying runs lost theirs too. The reviewer also found that one cited run had stopped at an
earlier guard and had never deployed.

The fix moves the check and download before the deploy, keeps the capture non-blocking, and passes
the kept file by an explicit flag. Local behavior tests passed.

Later, three live deployments ran the changed job. In each one, the capture, deploy, and evidence
steps succeeded with no warning annotation. One of the three runs still listed the build artifact
hours later. Thus a deployment does not always remove it, and these runs do not show that a removal
happened before the evidence step. They show that the evidence step no longer depends on it.

