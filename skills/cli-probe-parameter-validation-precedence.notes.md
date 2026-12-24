# Notes: cli-probe-parameter-validation-precedence

Supporting evidence for the main skill. The main skill holds the decision rules; this file holds
the provenance, commands, and observed output. Host paths and account names are left out on
purpose.

## Provenance

- Source: offline CLI review of the public Comet repository on 2026-11-11, at source revision
  `9aeae00d5de0bfa1dd7050b4b8dba716473efdd0` (editable install, Typer 0.20.x / Click 8.4.x,
  Python 3.12.14).
- Subject: a reported family of body-level validation defects in one batch-submit subcommand
  (public issue LLM360/comet#4343). Each reported value produced exit 1 and a single message on
  stdout instead of the framework usage-error contract (exit 2, stderr).
- The issue was verified, not fixed, in this session. The main skill captures the probe trap that
  appeared during that verification.

## Staged probe sequence that showed the precedence

All commands were argument-validation probes only. No request reached a gateway, and the input
file was a local scratch file.

Step 1 — invalid body value with a required option missing:

```console
$ <cli> batch submit --priority bogus /tmp/definitely-not-there.json
Usage: <cli> batch submit [OPTIONS] {input_file}
Try '<cli> batch submit -h' for help.
│ Invalid value for 'input_file': File '/tmp/definitely-not-there.json' does not exist. │
rc=2
```

The framework rejected the missing file before the required `--model` check.

Step 2 — add an existing input file, still no `--model`:

```console
$ printf '{"model":"m"}\n' > /tmp/sweep_dummy.jsonl
$ <cli> batch submit --priority bogus /tmp/sweep_dummy.jsonl
Usage: <cli> batch submit [OPTIONS] {input_file}
│ Missing option '--model'. │
rc=2
```

Step 3 — add `--model`, keep the invalid body value:

```console
$ <cli> batch submit --priority bogus --model test/model /tmp/sweep_dummy.jsonl
--priority must be one of low, normal, high
rc=1
```

stdout carried the message; stderr was empty. The same shape held for three more body checks with
the same staging:

| Body value | stdout message | rc |
| ---------- | -------------- | -- |
| `--workload-type bogus` | `--workload-type must be one of agentic_rollout, synthetic_task_generation, unclassified` | 1 |
| `--deadline-s -1` | `--deadline-s must be greater than 0` | 1 |
| `--cluster definitely-not-the-context` | `--cluster does not match the deployment context` | 1 |

The handler source at the tested revision showed the four checks as `typer.echo(...)` plus
`raise typer.Exit(1)`, placed after runtime resolution and before the input file resolve and URL
construction. Correct-by-contrast probes on the same revision returned exit 2 for a missing
`--model`, an unknown command, an unknown flag, and an invalid batch id.

## Why the early probes were a trap

The first two stops returned exit 2, which is the documented usage-error code for the CLI. A
comparison that checked only the exit code would record "usage refusal, contract met" and miss
that the branch under test never ran. The task required recording the exit code, the stream, and
the message shape. The stream split (stdout versus stderr) and the message text showed which
layer produced each result.

## Verification boundary

- Offline, read-only probes only; no gateway, cluster, or database was contacted.
- The probe used the checkout's editable console script, resolved by explicit path, and the source
  revision in the report matches that checkout.
- No fix was implemented in this session. The skill records the probe method, not a code change.
