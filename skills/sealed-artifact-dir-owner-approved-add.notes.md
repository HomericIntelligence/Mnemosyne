# Notes: sealed-artifact-dir-owner-approved-add

Privacy-safe supporting evidence. Hostnames, paths, account names, product
names, and internal identifiers are intentionally generalized.

## Retry after an unverified restore kept the sealed directory open

An operational cleanup script ran as the service account against a shared
artifact directory with mode 555. The script opened a temporary owner-write
window with chmod u+w and an EXIT trap that restored the mode captured at
startup.

The first run stopped on an error before the normal close step. The restore
did not take effect. The trap suppressed its error output and ignored its
status with a silent default. The directory stayed at mode 755.

A later run captured 755 with stat -c %a as the original mode, and its trap
restored 755. The directory stayed writable until the script was replaced.

The fixed script used the documented sealed mode 555 as the restore target,
reported the mode state at start, verified the readback after the normal
close, and warned with the exact manual chmod command when the readback
disagreed. The next run restored and verified 555.

The same window pattern can open for an owner-approved move or deletion in a
sealed directory, not only for an add. The baseline rule is the same.

Limit: the exact reason the first restore failed was not determined. The
rule does not depend on that cause: a baseline read from live state can be
wrong on a retry, so the baseline must be durable and the restore must be
verified.
