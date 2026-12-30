---
name: nats-jetstream-max-delivery-advisory-capture
license: BSD-3-Clause
description: "Capture JetStream consumer max-delivery advisories in a durable stream and turn them into a dead-letter record. Use when: (1) an advisory stream stays empty after a consumer exhausts its delivery count, (2) a stream subject filter for a broker advisory subject uses one wildcard token, (3) reconciliation compares the advisory record type with the subject text, or (4) a pull consumer produces no max-delivery advisory in a test."
category: debugging
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - nats
  - jetstream
  - advisory
  - max-deliveries
  - subject-filter
  - wildcard-token
  - dead-letter
  - reconciler
  - consumer
  - pull-consumer
  - push-consumer
  - live-broker-test
---

# NATS JetStream Max-Delivery Advisory Capture

**Supporting cases:** [notes](./nats-jetstream-max-delivery-advisory-capture.notes.md)

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-30 |
| **Objective** | Retain JetStream max-delivery advisories in a durable stream and build one dead-letter record for each exhausted delivery. |
| **Outcome** | Successful. A durable advisory stream captured one record per exhausted push delivery, and the reconciler created the dead-letter record from the authoritative source sequence. |

## When to Use

- A durable stream must capture JetStream consumer advisories, and the stream stays empty after a consumer reaches its delivery limit.
- A subscriber has no client identity for a message that received no disposition, so the advisory stream must supply the authoritative source sequence.
- A stream subject filter ends with one wildcard token for a broker subject that has two trailing variable tokens.
- Reconciliation code compares the advisory record `type` field with the advisory subject text.
- A test drives the exhaustion with a pull subscription and expects a max-delivery advisory.

## Verified Workflow

### Quick Reference

```text
# Broker subject (7 tokens):
$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.<stream>.<consumer>

# Correct durable stream filter (7 tokens, two wildcard tokens):
$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.*.*

# Advisory record:
{"type":"io.nats.jetstream.advisory.v1.max_deliver",
 "stream":"<stream>","consumer":"<consumer>",
 "stream_seq":1,"deliveries":1}
```

### Suggested Approach

1. Build the stream subject filter with the same token count as the advisory subject. The broker publishes the subject `$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.<stream>.<consumer>`. It has two variable trailing tokens, so the filter needs two wildcard tokens, for example `$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.*.*`. You can also use the exact subject for one binding.

2. Confirm the filter matches. A filter with one wildcard token matches no max-delivery advisory. The broker reports no error, and the stream stays empty. Compare the filter tokens with one observed advisory subject before you debug other causes.

3. Match the advisory record by its `type` field, not by the subject text. The record `type` is `io.nats.jetstream.advisory.v1.max_deliver`. It does not contain the subject prefix `$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES`. Match the exact type or the `max_deliver` suffix, then compare the `stream` and `consumer` fields to select one binding.

4. Read the source position from the advisory record. The `stream_seq` field is the authoritative source sequence. The `deliveries` field gives the delivery count at exhaustion. Fetch the source message with `stream_seq`, and build one terminal dead-letter record from that message. Do not derive the identity from the subscriber.

5. Create the advisory stream before a consumer can exhaust its deliveries. The broker publishes an advisory only while an interested stream or subscription matches the subject. A reconciliation pass that runs first finds no record.

6. Exhaust a delivery with a bound push consumer to test the path. Create the consumer with an explicit acknowledgement policy, a small `max_deliver` value, and a short `ack_wait`. Receive one message and send no disposition. Wait until the acknowledgement wait expires more times than `max_deliver`. Then read the advisory stream.

7. Do not use a pull consumer to produce the advisory in a test. On the tested broker, a pull subscription that received a message and sent `nak` at `max_deliver=1` published no max-delivery advisory. Use the bound push path, or write the source record directly in a unit test.

8. Keep the advisory scan bounded. Read a limited sequence range, skip records that do not decode or do not name the requested stream and consumer, and create one dead-letter record per accepted advisory.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Use one wildcard token in the stream filter | A stream subject filter of `$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.*` | A wildcard token matches exactly one token. The advisory subject has two variable tokens, so no advisory reached the stream, and the broker reported no error. | Compare the filter token count with one observed advisory subject. |
| Match the record type with the subject text | A reconciler check that the record `type` equals `$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES` | The record `type` is `io.nats.jetstream.advisory.v1.max_deliver`. Every record failed the check, and the reconciler returned nothing. | Match the documented record type, then select the binding by the `stream` and `consumer` fields. |
| Test exhaustion with a pull subscription | A pull consumer with `max_deliver=1`; fetch one message and send `nak` | The broker published no max-delivery advisory for that delivery. The advisory stream message count did not change. | Use a bound push consumer with an expired acknowledgement wait to produce the advisory. |
| Set the broker payload limit with a command-line flag | A server start command with `--max_payload <bytes>` | The pinned server rejected the unknown flag. The payload limit is a server configuration field, not a command-line flag. | Put `max_payload` in the server configuration file. |

## Results & Parameters

### Configuration

```yaml
advisory_stream:
  subjects:
    - "$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.*.*"
  retention: limits
  discard: old
  storage: file
  max_age: 30d
consumer_for_emission_test:
  ack_policy: explicit
  max_deliver: 1
  ack_wait: 0.5s
  disposition: none
advisory_record:
  type: io.nats.jetstream.advisory.v1.max_deliver
  identity: [stream, consumer, stream_seq]
  count_field: deliveries
server:
  max_payload: <bytes above the largest retained envelope>
```

### Expected Output

- The advisory stream contains one record for each exhausted delivery.
- The record names the `stream`, the `consumer`, the authoritative `stream_seq`, and the `deliveries` count.
- The reconciler fetches the source message by `stream_seq` and publishes one terminal dead-letter record.
- A stream filter with one wildcard token produces an empty advisory stream and no broker error.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Local isolated broker | Pinned server v2.15.1 with file-backed JetStream | Filter with one wildcard token captured no advisory. Filter with two wildcard tokens captured one. A pull consumer `nak` captured none; a bound push consumer with an expired acknowledgement wait captured one. See [notes](./nats-jetstream-max-delivery-advisory-capture.notes.md). |

## References

- [NATS JetStream acknowledgement subject stream coverage](./nats-jetstream-ack-subject-stream-coverage.md)
- [NATS subscriber ack at-most-once design](./nats-subscriber-ack-atmost-once-design.md)
- [NATS JetStream consumers](https://docs.nats.io/nats-concepts/jetstream/consumers)
