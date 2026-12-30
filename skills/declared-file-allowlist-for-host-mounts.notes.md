# Notes: declared-file-allowlist-for-host-mounts

Supporting evidence for the main entry. Privacy screened: no repository, organization, user,
issue, internal path, hostname, or session identifiers.

## Source change

A container worker runtime added a shared host toolchain directory for a less trusted
container workload. An early design mounted the whole toolchain root read-only and used a
filename denylist. The review found that the read-only mount still disclosed undeclared
descendants, including cache, session, and credential files. The denylist missed existing
undeclared payload and could not cover future additions.

The final policy used a structural allowlist. Only declared executables and the real parent
directories that reach them were exposed. The root had to be absolute, outside protected
roots, owned by the intended service user, and free of group or other write permission.

## Path seams

The root and declared relative executable paths were rejected when they contained parent
traversal, control characters, newline, or launcher delimiters. The same raw rules applied to
retained values from an earlier stage and to the search path inherited by a child process.
Canonicalization alone was insufficient because it collapses `..` and `.` components. A raw
parent traversal was accepted until the check ran before normalization, and a `..` alias
could hide from a reservation check after canonicalization.

## Executable probe

Startup checks invoked the declared executables with a private environment and bounded
timeouts. They accepted structured output with the expected implementation and an accepted
final version. Incomplete and prerelease version output was refused. A zero exit status was
not sufficient identity evidence.

## Test evidence and limits

The source change added unit tests for structural payload restriction, raw and retained
traversal, retained alias forms, incomplete or prerelease version output, and executable
identity. One negative containment test did not reach the intended branch until it used a
real executable outside the root; an absent outside path failed at lookup.

The tests used an injected engine and stand-in executables. A real container engine was not
available in the source environment, so real-container execution and dynamic-loader behavior
remained unverified. The source change recorded that limit and did not claim real-container
acceptance evidence.
