# pytest-autouse-fixture-monkeypatch-undo — notes

## Evidence

A module-level autouse fixture patched a group-name lookup through the function-scoped `monkeypatch` instance. One test injected a failing publish call, then called `monkeypatch.undo()` before the second attempt.

On a CI runner without the real host group, the second attempt reached the atomic write helper and raised `PermissionError: cannot resolve the administrator group`. The autouse stub was already gone. The same test passed on a developer host that has the group. The same module had a comment about this hazard at another undo site.

## Fix

The temporary patch became a `with monkeypatch.context() as patch:` block. The autouse patch stayed outside the block and remained active. The second attempt then reported the intended refusal, not the host error.

## Verification

- Focused test passed with the scoped patch.
- Full module passed.
- The test no longer depends on a host group.

## Limits

- Verified with pytest's function-scoped `monkeypatch` fixture.
- The autouse fixture used the same fixture instance, which is the standard pytest behavior.
- No production code changed.