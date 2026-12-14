# Notes: macos-caffeinate-prevent-idle-sleep

Evidence and provenance for the parent skill file. No PII, paths, or session
identifiers are included; only reusable command behavior and host versions.

## Source

A local macOS workstation session: keep the machine awake while agents work,
including runs where the screen saver must stay visible. Commands and flag
semantics were confirmed directly on the host during that session.

## Verification (verified-local, 2026-12-14)

Host: macOS 26.7.3, Darwin 25.6.0.

`caffeinate --help` usage line:

```text
usage: caffeinate [-disu] [-t timeout] [-w Process ID] [command arguments...]
```

Run 1, system assertion only:

```bash
caffeinate -i -t 4 & sleep 1; pmset -g assertions
```

Result: `pid <N>(caffeinate)` entry with `PreventUserIdleSystemSleep` named
`caffeinate command-line tool`; `Timeout will fire in 4 secs
Action=TimeoutActionRelease`.

Run 2, display assertion added:

```bash
caffeinate -di -t 4 & sleep 1; pmset -g assertions
```

Result: the same PID now holds both `PreventUserIdleSystemSleep` and
`PreventUserIdleDisplaySleep`; timeout still fires.

Run 3, after expiry and `wait`: all `caffeinate` entries gone from
`pmset -g assertions`; baseline returns (system services shown at that moment:
`PreventUserIdleDisplaySleep 1`, `UserIsActive 1`, others `0`).

## Flag semantics (man caffeinate, confirmed on this host)

| Flag | Assertion | Side effect |
| --- | --- | --- |
| `-i` | PreventUserIdleSystemSleep | System does not idle-sleep. |
| `-d` | PreventUserIdleDisplaySleep | Display does not idle-sleep. |
| `-u` | UserIsActive | Declares the user active; turns the display on if off and restarts the idle timers the screen saver depends on. Default 5 second timeout unless `-t` given. |
| `-t <sec>` | — | Drops the assertion after the given seconds. |
| `-w <pid>` | — | Drops the assertion when the process exits. |
| `<command>` | — | Assertion spans the command's execution. |

## Caution

`caffeinate` does not override lid-close sleep on a MacBook. Clamshell use
requires AC power and an external display.
