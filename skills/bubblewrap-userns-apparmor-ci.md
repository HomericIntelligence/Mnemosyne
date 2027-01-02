---
name: bubblewrap-userns-apparmor-ci
license: BSD-3-Clause
description: "Use when bubblewrap (bwrap) fails with 'loopback: Failed RTM_NEWADDR: Operation not permitted' on an Ubuntu 24.04 CI host, when a sandbox confinement test skips at module level, or when AppArmor restricts unprivileged user namespaces before a bwrap test step."
category: ci-cd
date: 2027-01-02
version: "1.0.0"
user-invocable: false
verification: verified-ci
tags: [bubblewrap, bwrap, sandbox, confinement, user-namespace, apparmor, ubuntu-24-04, loopback, ci, privileged-job]
---

# Bubblewrap User Namespace AppArmor Block in CI

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2027-01-02 |
| **Objective** | Let real bubblewrap confinement tests run on a hosted Ubuntu 24.04 CI host without weakening their isolation checks. |
| **Outcome** | Operational. A guarded host sysctl step let the unchanged bwrap confinement module run and pass in the required CI job. |

## When to Use

- A bubblewrap (bwrap) probe or sandbox test fails with `bwrap: loopback: Failed RTM_NEWADDR: Operation not permitted`.
- A sandbox confinement test module skips at module level on a hosted Ubuntu 24.04 runner.
- The CI job requires real namespace isolation, but the host blocks unprivileged user namespaces through AppArmor.
- A workflow fails because a required sanitized job reports zero executed tests after the sandbox module skips.

Do not use this skill for a missing loader or missing bind inside the probe. That failure is a probe environment defect; keep this skill for a host kernel or AppArmor refusal before the sandbox program starts.

## Verified Workflow

### Quick Reference

On an ephemeral bare-host CI runner where the test step has `sudo`, clear the Ubuntu 24.04 AppArmor restriction only when this sysctl exists:

```bash
if [ -e /proc/sys/kernel/apparmor_restrict_unprivileged_userns ]; then
  sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
fi
```

Then run the unchanged confinement test and keep every isolation flag:

```bash
python -m pytest tests/<sandbox-module>.py --junitxml sandbox-confinement.xml
```

Keep `--unshare-net` and the loopback setup. Do not remove them to bypass the failure.

### Suggested Approach

1. Read the exact probe or test error from the job log. `RTM_NEWADDR` with `loopback` means the kernel denied the network-address operation after `bwrap --unshare-net`; it is not a missing binary or a bad bind mount.
2. Check whether the host exposes `/proc/sys/kernel/apparmor_restrict_unprivileged_userns`. If it exists and the job runs on an ephemeral bare-host runner with root permission for the CI step, set it to `0` before the sandbox test step. Use the existence guard so the same workflow also runs on kernels without this interface.
3. Keep the confinement test itself unchanged. The test must still prove that a process inside the sandbox cannot create, read, or remove files outside the sandbox root and cannot connect outward.
4. Keep the test in a bare-host job. A container job that cannot create user namespaces cannot pass this test. Do not accept a module-level skip or zero passing tests as proof that confinement works.
5. If the job runs in an unprivileged container or has no permission to write the sysctl, do not weaken the test. Move the test to a privileged bare-host job or use a CI host where unprivileged user namespaces are permitted.
6. Confirm the result in the CI record: the probe succeeds, the module runs, the JUnit result has one or more passing cases, and no case is skipped at module level.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ---------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Let the module skip at module level when the bwrap namespace probe failed, and treated the skip as an environment limit. | The required job rejects a module-level skip and reports zero passing tests, so the required check fails. | A skip hides a host policy refusal. Resolve the host permission or move the test to a capable job. |
| Attempt 2 | Ran the confinement module on a hosted Ubuntu 24.04 runner without changing the AppArmor user-namespace restriction. | bwrap failed during loopback setup with `Failed RTM_NEWADDR: Operation not permitted`, so the module could not execute. | Check the host restriction before blaming the sandbox test or its binary. |

## Results & Parameters

### Configuration

```yaml
runner: ephemeral bare-host Ubuntu 24.04 runner
privilege: sudo permitted before the test step
sysctl_file: /proc/sys/kernel/apparmor_restrict_unprivileged_userns
sysctl_value: "0"
bwrap_network_flag: --unshare-net
confinement_test_changes: none
```

### Expected Output

- The bwrap namespace probe returns success instead of `RTM_NEWADDR: Operation not permitted`.
- The sandbox confinement cases run and pass.
- The JUnit result has passing cases and no module-level skip.
- The test still rejects file creation, reads, unlinks, and network connections outside the sandbox.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A containerized service repository | Bare-host CI sandbox test job | The bwrap probe failed on hosted Ubuntu 24.04 with the loopback `RTM_NEWADDR` error; a guarded sysctl step made the unchanged confinement tests pass in CI. See [notes](../skills/bubblewrap-userns-apparmor-ci.notes.md). |

## References

- [Bubblewrap](https://github.com/containers/bubblewrap)
- [Linux user namespaces](https://man7.org/linux/man-pages/man7/user_namespaces.7.html)
- [Local test environment guard divergence](local-test-env-guard-divergence.md)
