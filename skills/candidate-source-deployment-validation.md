---
name: candidate-source-deployment-validation
license: BSD-3-Clause
description: "Validate an un-deployed candidate source tree against live deployment contexts from cluster login nodes when the workstation lacks cluster tools or a lane's public client link, gateway record, or credential is incomplete. Use when: (1) pre-release validation must exercise merged candidate source against real deployment contexts without a deployed client, (2) context render succeeds but lane auto-selection fails because a client link is missing, (3) one cluster lacks a public gateway record, or (4) static readiness can run against cluster image stores while live load or smoke needs unavailable credentials."
category: evaluation
date: 2026-12-27
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - deployment
  - validation
  - candidate-source
  - node-local
  - login-node
  - context-render
  - static-readiness
  - public-client
  - gateway-record
  - credential-boundary
---

# Candidate-Source Deployment Validation

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-27 |
| **Objective** | Exercise merged candidate source against live deployment contexts and cluster image stores when the workstation has no scheduler or client tools and one or more lane publication artifacts are incomplete. |
| **Outcome** | Operational. Static context renders and static readiness passed where the public artifacts allowed it. A missing public gateway record, missing client link, and missing credential were recorded as exact blocking evidence instead of a false live-smoke result. |
| **Verification** | verified-local from two cluster login nodes; temporary node-local copies were removed after the checks. |

Static candidate checks prove what the candidate source renders and which image
and configuration checks pass on a cluster. They do not prove that a live lane
accepted a load or served a request. Check each publication artifact and keep
each claim inside the evidence that actually ran.

## When to Use

- You must validate merged candidate source against real deployment contexts before a release, but no deployed client exists for that lane.
- The workstation lacks scheduler and service tools, while cluster login nodes have the cluster roots and image stores.
- A context render succeeds with an explicit deployment context, but automatic lane selection fails because a public client link is missing or invalid.
- One cluster's public deployment root lacks its gateway record while another registered lane root has one.
- Static readiness uses the cluster image store, but live load or smoke is blocked by a missing lane credential.

Do not use this entry for a live status probe or a live smoke test. Use
[serving-variant-validation-evidence](serving-variant-validation-evidence.md)
to bind launch and measured evidence once a real validation job runs. Use
[service-validation-fresh-isolated-allocation](service-validation-fresh-isolated-allocation.md)
for a fresh scheduler allocation and its cleanup.

## Verified Workflow

### Quick Reference

```bash
# 1. Create a node-local temporary directory on each target cluster login node.
ssh <cluster-login> 'mktemp -d /tmp/<validation-dir>.XXXXXX'

# 2. Archive only the exact candidate commit with all build assets, then
#    extract it on the login node.
git archive <candidate-sha> <packaging-assets...> \
  | ssh <cluster-login> 'tar -x -C <node-local-dir>'

# 3. Build a locked environment without development dependencies.
ssh <cluster-login> 'cd <node-local-dir> && <sync-tool> sync --locked --no-dev'

# 4. Render and syntax-check one selection with an explicit context path.
ssh <cluster-login> 'cd <node-local-dir> && \
  <venv>/bin/<cli> --deployment-context <node-local-dir>/<context-file> \
  recipe <model> --self-launch > <output>.sbatch && bash -n <output>.sbatch'

# 5. Run static readiness with the cluster image store.
ssh <cluster-login> 'cd <node-local-dir> && \
  <venv>/bin/<admin-cli> validation model <model> \
  --images-dir <cluster-image-store> --details --json'

# 6. Remove the node-local directory and temporary outputs after the checks.
ssh <cluster-login> 'rm -r <node-local-dir> <output>.sbatch <readiness>.json'
```

### Suggested Approach

1. **Separate static checks from live smoke.** Classify the work as
   candidate-context render and syntax check, static model and image readiness,
   or a live load and request. Static checks do not prove live serving. Stop
   before a live command when its required publication artifacts are absent.

2. **Use a node-local copy on each cluster login node.** Archive the exact
   merged candidate source from the repository and extract it to a temporary
   directory under the login node's local temporary filesystem. Do not create a
   development checkout on shared storage. Include every asset that the package
   build requires: readme and license metadata plus directories or files named
   by build forced-include rules. A partial archive can fail the build before any
   validation starts. Use the locked dependency sync and remove the temporary
   copy after the checks.

3. **Pass the absolute deployment context and stay on the matching cluster
   host.** Context render may work with an explicit context path even when
   automatic lane selection is unavailable. A render with an explicit context
   still checks the selected deployment root. If the selected root has no
   gateway record and a different registered lane root has one, the client
   refuses with a public root mismatch. Run the check on a host where the target
   cluster root exists. Do not create, copy, or alter a public gateway record.
   If the record is absent, keep the exact refusal as the blocking evidence.

4. **Check each selection, not only the default.** For every changed default,
   explicit engine selection, and named variant, run the render and shell syntax
   check. Assert the engine command, parallelism fields, image digest, and
   context length in the rendered output. Run the static readiness validator with
   the cluster image store and count each check status. Record the selected
   variant name with the result so a default and an explicit variant cannot be
   confused.

5. **Treat live smoke as three independent gates.** A live lane request needs a
   published client link (a valid link to an installed client version directory),
   the lane's public gateway record, and a usable lane credential. Check each one
   directly. If one is missing, do not attempt the live load or smoke command, do
   not repair the public root, and do not substitute a credential from another
   lane. Record the exact command and error for the missing gate.

6. **Record per-cluster evidence and clean up.** Keep one result per cluster and
   selection: exact command, exit status, syntax result, resolved engine and
   parallelism, static check statuses, and each unavailable gate. Remove the
   node-local copy and temporary outputs. Report the remaining operator actions
   separately from the checks that passed.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Ran candidate render on the workstation | Invoked the candidate client with a deployment context from a host without cluster roots or scheduler tools | Selection refused because the service principal and cluster host were not registered there | Run candidate static checks in a node-local copy on the matching cluster login node |
| Synced a partial source archive | Archived only the source package and project manifest | The package build failed on missing readme metadata, then on a missing forced-include asset directory | Include all build metadata and forced-include assets in the archive before syncing |
| Used automatic lane selection for render | Relied on `--lane` selection on a login node | The public client refused because the lane client link was absent or not a symbolic link | Use the explicit deployment context for static render; keep the missing client link as a separate live-smoke blocker |
| Rendered one cluster's context on the other cluster's login node | Reused a context whose public root existed only on the other cluster | The selected path was absent while an alternate registered lane root existed, so the client refused with a root mismatch | Run each cluster's context on its own host, or record the exact missing public record as a blocker; never fabricate it |
| Treated static validation as live smoke | Reported a passing render and readiness result as a serving pass | Static checks do not authenticate or load a model; the missing credential and client link blocked the live command | Report static and live evidence separately and record each unavailable gate |

## Results & Parameters

### Configuration

```yaml
candidate_source_validation:
  source: exact merged candidate commit
  location: node-local temporary directory on each cluster login node
  archive: include build metadata and all forced-include assets
  environment: locked sync without development dependencies
static_checks:
  context: absolute deployment context path for the matching cluster
  render: [default, explicit_engines, named_variants]
  syntax_check: enabled
  assertions: [exit_code, engine_command, parallelism, image_digest, context_length]
  readiness: static model validator with the cluster image store
live_smoke:
  required_gates: [published_client_link, lane_gateway_record, usable_lane_credential]
  missing_gate: do_not_attempt_live_load_or_smoke
  forbidden_actions: [edit_public_root, create_client_link, reuse_other_lane_credential]
cleanup:
  remove: [node_local_copy, temporary_render_outputs, temporary_readiness_json]
```

### Expected Output

- One static result per cluster and selection: render exit code, shell syntax
  result, resolved engine and parallelism, image digest, context length, and
  static readiness check statuses.
- A passed or blocked verdict for each cluster without a claim that a blocked
  static check passed.
- A separate list of live-smoke gates and their exact errors or absence.
- A clean removal result for every temporary node-local copy and output file.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------------- |
| A clustered serving platform | Two cluster login nodes; changed recipes across default, explicit, and named-variant selections | One cluster passed all context renders and all static readiness checks; the other passed static readiness but its context render was blocked by a missing public gateway record. Live smoke was blocked by a missing client link and missing lane credential. See [notes](./candidate-source-deployment-validation.notes.md). |

## References

- [serving-variant-validation-evidence](serving-variant-validation-evidence.md) — bind launch and measured evidence after a real job runs.
- [serving-default-recipe-switch](serving-default-recipe-switch.md) — default selection changes and derived validation records.
- [public-client-resolve-without-environment](public-client-resolve-without-environment.md) — public client selection from disk and explicit context resolution.
- [service-validation-fresh-isolated-allocation](service-validation-fresh-isolated-allocation.md) — isolated allocation validation and teardown.
