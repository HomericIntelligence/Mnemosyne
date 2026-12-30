---
name: sbatch-script-placement-flags-fail-closed
license: BSD-3-Clause
description: "A job script that relies on scheduler placement options cannot see them, because the submitter consumes those options. Require the same values as leading script arguments and refuse any run that omits or misstates them. Use when a Slurm batch script needs partition, QoS, and account placement, a manual sbatch run can land silently on the submitter's default placement, or a caller passes placement as sbatch options."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: unverified
tags: [slurm, sbatch, job-script, placement, fail-closed, guard, argument-contract]
---

# Job Scripts Must Fail Closed on Placement Flags

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Stop a Slurm job script from running silently on the submitter's default partition, QoS, and account when the caller omits the placement. |
| **Outcome** | Operational. The build scripts now refuse a manual run that omits the three placement flags, before the job writes anything. |

A job script cannot read the scheduler options that the submitter passes to the
submit command. `sbatch --partition=P --qos=Q --account=A script.sbatch args...`
consumes the options before it starts the script, so the script never sees them.
A manual `sbatch scripts/build-job.sbatch ...` without the options runs silently
on the submitter's default placement. A large job can then land on the wrong
partition, QoS, and account, which is the failure that this pattern prevents.

## When to Use

- A batch script gets its partition, QoS, or account from scheduler options and
  must verify that placement before it writes anything.
- A manual run of the script is possible and the operators must not trust it.
- A caller (an automation tool, a CLI, a schedule) passes placement as submit
  options and the script must still enforce it.
- A review or audit flags that a script has no equivalent of the caller-side
  guard, so the manual path is fail-open.
- A script whose placement record comes from a profile or another source that
  the script cannot read.

## Verified Workflow

### Quick Reference

```bash
# 1. The caller passes the placement twice: as submit options (for placement)
#    and as leading script flags (for validation).
sbatch --partition=P --qos=Q --account=A script.sbatch \
  --partition=P --qos=Q --account=A REMAINING_ARGS...

# 2. The script parses the leading flags and refuses any malformed or absent
#    value before it writes anything.

# 3. A manual run that omits the flags refuses: exit 2, usage on stderr, no work.
```

### Suggested Approach

1. Pass the placement twice. The submit options place the job. The leading
   script flags give the script the values it must check. Pass the same
   values in both positions from the same record.
2. Parse the leading flags before any statement that writes state. Strip
   only the flags you own with a loop. Leave other flags to the script's
   own parser.
3. Refuse on a missing flag. Print the usage line naming the flags and the
   positional arguments. Exit with status 2, not 1, so a usage error is
   distinguishable from a build failure.
4. Validate the values against a plain-name pattern. Reject strings that
   contain whitespace, shell metacharacters, or other characters that are
   not valid identifiers. Exit with status 2.
5. Keep the guard before the first statement that writes files, logs, or
   other state. Report the flags and the usage line on stderr.
6. Validate the setting when the script runs a long stage: check the
   contract once with a sentinel input before the expensive stage. Re-run
   the first cheap stage and refuse before the expensive one starts.
7. Document the manual run command in the guide that the operator reads,
   with both positions shown.

Guard pattern:

```bash
usage="usage: script --partition=P --qos=Q --account=A ARGUMENTS"
partition=""; qos=""; account=""
while [ "$#" -gt 0 ]; do
  case "$1" in
    --partition=*) partition="${1#*=}"; shift ;;
    --qos=*) qos="${1#*=}"; shift ;;
    --account=*) account="${1#*=}"; shift ;;
    --) shift; break ;;
    *) break ;;
  esac
done
if [ -z "$partition" ] || [ -z "$qos" ] || [ -z "$account" ]; then
  echo "$usage" >&2
  exit 2
fi
if ! [[ "$partition" =~ ^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$ && \
         "$qos" =~ ^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$ && \
         "$account" =~ ^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$ ]]; then
  echo "placement values must be plain Slurm names" >&2
  exit 2
fi
```

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------------- | --------------- | ---------------- |
| Rely on the submit command alone | Removed the `#SBATCH --partition/--qos/--account` directive lines and relied on the caller's submit options. | A manual submit without the options ran silently under the submitter's default placement. A large build landed where the default partition had too few CPUs or memory for it. | The script never sees the options; put the guard in the script and require the same values as leading flags. |
| Leave the guard to the documentation | Documented the correct manual command with the three options. | The documentation records the rule, but a manual run without the options still starts and runs silently. | A manual command that can run is a fail-open path. The script must refuse. |

## Results & Parameters

### Configuration

```yaml
placement_arguments:
  partition: required
  qos: required
  account: required
  pattern: "^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$"
  usage_exit_code: 2
```

### Expected Output

- The manual run without the flags: exit 2, usage line on stderr, no file written.
- The manual run with missing positional arguments: the script's own usage error or failure, not the placement guard.
- The automated run: the same flags as submit options plus leading script flags.
- The caller's stage submission fails closed before any expensive stage runs.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A container-image build pipeline | Scheduler-backed job scripts with a caller-supplied placement record | Generalized identifiers; evidence in [notes](sbatch-script-placement-flags-fail-closed.notes.md) |

## References

- [Slurm sbatch reference](https://slurm.schedmd.com/sbatch.html)
- [Slurm job environment](https://slurm.schedmd.com/job_environment.html)
- [Job results must be verified from evidence](slurm-batch-job-result-verification.md)
