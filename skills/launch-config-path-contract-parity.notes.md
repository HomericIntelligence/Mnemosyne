# Notes: launch-config-path-contract-parity

## Source evidence

Review of an isolated canary launcher found a configuration file that was written under a mounted directory but never used. The launcher passed serialized JSON as the value of a priority-scheduler configuration flag. The production renderer wrote the same policy document to a file and passed the file path instead.

The correction wrote the file with private mode and passed its absolute path as it exists in the child container mount. Focused tests asserted that the flag value equals the file path, that the file contains the expected policy keys, and that the flag value is not inline JSON. The real child run remained a separate qualification gate because the local environment had no allocation for it.

## Privacy note

The identifiers, paths, image names, and service names of the source project are intentionally omitted.
