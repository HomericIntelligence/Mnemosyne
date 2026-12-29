# Supporting notes: test deadline false failure on slow storage

The main entry has the decision rule. These notes keep the measurements and the coverage limit.

## The incident

A milestone closeout verified a merged test-only fix. The relevant test module starts a gateway
subprocess in a fixture and waits for a reload marker file and for observation state. On this
shared-storage host the module failed 28 of 55 tests in a run that lasted 1017 s.

Another lane had reported the same failures and attributed them to an inclusion precondition: the
working tree was below an ancestor with 0775 and set-group-ID bits, and the loader refused that
ancestor. The reported cause looked correct because a single test reached a different error. It did
not explain the count.

## What the checks showed

| Check | Command shape | Result |
| ------- | -------------- | ------- |
| Baseline at unmodified target commit | `pytest -q <module>` from a 0775 parent | 28 failed, 27 passed (1017 s) |
| Control the reported precondition | `chmod 700 <parent>`, worktree below it, same command | 28 failed, 27 passed (1017 s) |
| Raise only the shared fixture wait | change the start-marker wait from 30 s to 180 s | 13 failed, 42 passed |
| One test with raised fixture wait | `pytest -q <module>::<cold-start-test>` | 1 passed in 74.53 s |
| Raise explicit short waits too | start helper and explicit 10 s / 30 s waits raised to 90 s / 180 s | two targeted observation-failure tests passed in 141.25 s |

The 13 failures that remained after the first change were the tests that pass an explicit short
bound. The helper signature has a default and the call sites override it:

```python
def wait_for(predicate, *, timeout_s=30): ...
wait_for(lambda: ..., timeout_s=10)
```

A raise of the default alone therefore cannot reach those calls.

## Why the duration was about 74 s

The fixture polls every 0.05 s for a file path that the subprocess writes after it starts. On the
shared filesystem a full subprocess start and reload-marker publication took longer than the 30 s
deadline. The polling loop is not a failure to wait longer; it ends at the deadline and raises
`AssertionError: condition did not become true` or `AssertionError: ... did not publish its reload
marker`.

## Scope and limits of the evidence

- The full test module did not complete with every wait scaled. A server restart cancelled that
  run; only the targeted tests and the partial count above exist.
- The baseline and the 0700 control used the same host and the same commit. No claim is made about
  CI runners or other hosts.
- The scaled waits are a diagnostic only. They were not committed to the branch because the task
  was to verify the merged fix, not to change test timing.
- A test that has a real race or a missing await is different: its failure text is also a timeout,
  but scaling the wait hides a defect. Confirm that the production join or event ordering is not
  also wrong before you close the diagnosis as an environment limit.

## Related corpus entries and why they did not cover this case

- `slurm-queued-srun-timeout-false-failure` covers `timeout N srun` wall-clock wrappers on a busy
  partition; it does not cover a fixture polling loop whose subprocess start is slow.
- `ci-transient-flake-and-environment-failures` covers CI-run and host-input flakes; it does not
  give the default-plus-explicit-wait enumeration or the scaled-scratch proof.
- `directory-repair-leaf-only` covers mode and ownership repair; its "do not fabricate a missing
  boundary root" rule remains valid and this entry does not change it.
