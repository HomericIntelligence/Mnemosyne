# Notes: Bubblewrap User Namespace AppArmor Block in CI

These notes record supporting evidence for the main skill. They do not add a second rule.

## Evidence

- A hosted Ubuntu 24.04 CI job ran a real bwrap confinement module in a bare-host step.
- The bwrap namespace probe returned `bwrap: loopback: Failed RTM_NEWADDR: Operation not permitted` with exit status 1.
- The test module uses `--unshare-net` and expects the loopback setup to work. It does not skip the sandbox checks when the namespace works.
- The workflow rejects a module-level skip and requires at least one passing test case. A skip therefore fails the required check.
- The host exposed `/proc/sys/kernel/apparmor_restrict_unprivileged_userns`. Setting it to `0` before the test step with `sudo` made the probe and all confinement cases pass.
- The same workflow keeps the file-existence guard so kernels without this AppArmor interface do not fail the sysctl command.
- The sandbox arguments and assertions stayed unchanged. The fix does not weaken the confinement test.

## Limits

- The sysctl step needs root permission on an ephemeral bare-host runner. It does not apply to an unprivileged container.
- Do not run the sysctl change on a shared host without owner authority. Use it in a disposable CI runner step.
- A different bwrap failure, such as a missing loader inside the probe, needs a probe-environment fix instead of this host-policy step.
- This rule answers only the host namespace refusal. It does not replace a general check of the runner image, probe command, or confinement assertions.
