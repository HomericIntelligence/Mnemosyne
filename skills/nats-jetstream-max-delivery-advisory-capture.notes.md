# Supporting Notes: NATS JetStream Max-Delivery Advisory Capture

Privacy note: project names, repository names, pull-request and issue identifiers, local paths,
hostnames, and deployment measurements are withheld. The evidence uses generic stream, consumer,
and subject names.

## Evidence summary

A subscriber that keeps failed messages in a dead-letter stream had no client identity for a message
that received no disposition. The design used the durable max-delivery advisory stream as the
authoritative source of the source stream sequence, then fetched the source message by that
sequence to build the dead-letter record.

The first durable advisory stream captured no records. A bound push consumer reached its delivery
limit and published an advisory, but the advisory stream message count stayed at zero. The repair
had three parts:

1. The stream subject filter used one wildcard token for a subject with two variable trailing
   tokens. The filter changed to `$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.*.*`.
2. The reconciler compared the advisory record `type` field with the advisory subject text. The
   actual record type is `io.nats.jetstream.advisory.v1.max_deliver`. The match changed to the
   recorded type, or its `max_deliver` suffix.
3. The emission test initially used a pull subscription that sent `nak` at `max_deliver=1`. That
   path published no advisory. The test changed to a bound push consumer that receives one message
   and sends no disposition until the acknowledgement wait expires.

## Observed broker subject and record

Pinned server version: v2.15.1, file-backed JetStream, started from a configuration file.

Advisory subject (7 tokens):

```text
$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.<stream>.<consumer>
```

Advisory record, as read back from the advisory stream:

```json
{
  "type": "io.nats.jetstream.advisory.v1.max_deliver",
  "id": "<server identifier>",
  "timestamp": "<RFC 3339 timestamp>",
  "stream": "<stream>",
  "consumer": "<consumer>",
  "stream_seq": 1,
  "deliveries": 1
}
```

## Verification matrix

The checks used a live broker and direct stream reads.

| Case | Setup | Result |
| --- | --- | --- |
| One wildcard token | Stream subject filter `$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.*`; bound push consumer with `max_deliver=1`, `ack_wait=0.5s`, no acknowledgement | Advisory stream message count stayed at 0 after the wait expired. No broker error. |
| Two wildcard tokens | Advisory stream recreated with `$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.*.*`; same consumer | Advisory stream message count became 1. The record named the stream, the consumer, `stream_seq`, and `deliveries`. |
| Pull consumer `nak` | Pull consumer with `max_deliver=1`; fetch one message, then `nak` | Advisory stream message count did not change. No max-delivery advisory was published. |
| Bound push consumer, expired wait | Bound push consumer with `max_deliver=1`, `ack_wait=0.5s`; receive one message and send no disposition | Advisory stream message count became 1 after the wait expired. |
| Reconciler end to end | Reconciler read the advisory stream, fetched the source message by `stream_seq`, and published a terminal dead-letter record | One dead-letter record with the source payload, the advisory `stream_seq`, and a terminal failure kind. |

## Broker configuration detail

The pinned server rejected a `--max_payload` command-line flag with `flag provided but not defined`.
The server accepted `max_payload` as a top-level server configuration file field. The payload limit
must be larger than the largest retained dead-letter envelope.

## Boundaries

- The pull-consumer result applies to the tested server version and to a single delivery that
  received `nak` at `max_deliver=1`. A different server version or a different pull path can change
  the emission behavior. Verify one observed advisory before you conclude that advisories are
  disabled.
- The advisory record is published by the broker. A client cannot create it without a consumer
  that reaches its delivery limit.
- The advisory `stream_seq` identifies a source message only while the source stream retains that
  sequence. Size the source retention to the reconciliation interval.
