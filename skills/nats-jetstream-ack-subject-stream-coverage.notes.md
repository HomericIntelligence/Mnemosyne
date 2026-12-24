# Supporting Notes: NATS JetStream Acknowledgement Subject Stream Coverage

Privacy note: project names, repository names, pull-request and issue identifiers, local paths,
hostnames, internal subject names, and deployment measurements are withheld. The guidance uses
generic service names and subject families.

## Evidence summary

A multi-service workflow used a publish wrapper that selected JetStream whenever the broker
connection had a JetStream context. The stream configuration covered event and control subject
families, but it did not include the acknowledgement reply subject family.

The acknowledgement handler published an acknowledgement after it accepted a worker fact. The
publish returned `No responders available for request` while the broker connection was healthy and
event publishes continued to work. Repeated acknowledgement failures opened the client circuit
breaker. The handler then dead-lettered additional acknowledgements and logged that it was dropping
publishes while the circuit was open. Receivers retained their journals until they observed the
owner acknowledgement.

The repair had three parts:

1. Add the acknowledgement subject wildcard to the stream subject definition.
2. Extend existing streams during startup. A stream that already exists does not gain a new subject
   filter from a create-only initializer. Fetch the existing configuration, append each required
   filter that is absent, preserve the other configuration, and update the stream only when the
   subject set changed.
3. Route durable publishes for acknowledgement subjects to the same stream, and add regression
   coverage for retained acknowledgements and message identity isolation.

The live stream was updated while the services were connected. The next acknowledgement publish
succeeded, the client logged a half-open probe followed by a closed circuit, and pending command
delivery continued. The code change included the startup extension so a future deployment does not
need a manual broker edit.

## Verification details

The broker client was compiled with a standalone test harness against an isolated broker:

- Fresh broker: stream creation produced a stream with the acknowledgement wildcard. The normal
  publish method and the durable publish method both succeeded, and the retained acknowledgement
  message was readable by subject.
- Pre-existing broker: the stream was created with the old subject set before the client ran. The
  initializer added the acknowledgement wildcard. The old subject filter set remained, and both
  publish methods succeeded.

The first pre-existing-stream harness fixture used default stream policy values. The durable
publish check failed because the helper intentionally validates file storage, limits retention,
deduplication window, and discard policy before it publishes. After the fixture seeded the same
stream policy as the service configuration, the upgrade check passed. A test fixture for an
existing-stream upgrade must reproduce the service stream policy; otherwise a policy mismatch can
mask or imitate the subject-filter result.

The implementation also added a regression test inside the service test suite. The test asserts
that a normal publish of an acknowledgement subject returns success and that the stream retains the
payload. It also adds the acknowledgement subject to the raw-message-identity collision cases so
the scoped message identifier covers the acknowledgement family.

## Boundaries

- This rule applies to a publisher that uses the JetStream publish path for every subject when a
  JetStream context exists. A core NATS publish does not require a stream subject filter.
- Adding a subject filter is not a substitute for connection recovery, retention sizing, or
  consumer ack policy. Those rules have separate entries.
- A stream-exists error during creation is not success by itself. The existing stream can have an
  old subject set or different policy. Verify the existing configuration and update only the
  missing filters.
- Some brokers and client versions return a no-responders status for an unmatched JetStream publish
  subject. Read the actual error text and verify connection state before you choose the recovery
  branch.
