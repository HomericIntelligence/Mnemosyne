---
name: nats-jetstream-ack-subject-stream-coverage
license: BSD-3-Clause
description: "Include every published subject family, including acknowledgement and reply subjects, in the durable stream subject filter and extend existing streams idempotently. Use when a JetStream publish fails with no responders on a healthy connection, acknowledgement or control publishes fail while event publishes succeed, an existing stream omits a new reply subject, or a publish circuit breaker and dead-letter queue collect acknowledgement failures."
category: architecture
date: 2026-12-24
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - nats
  - jetstream
  - stream
  - subject-filter
  - acknowledgement
  - reply-subject
  - publish
  - circuit-breaker
  - dead-letter
  - idempotent-upgrade
  - fresh-and-existing-stream
  - broker-test
---

# NATS JetStream Acknowledgement Subject Stream Coverage

**Supporting cases:** [notes](./nats-jetstream-ack-subject-stream-coverage.notes.md)

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-24 |
| **Objective** | Keep JetStream subject filters complete for every published subject family, including acknowledgement and reply subjects. Extend existing streams without deleting state. |
| **Outcome** | Successful. A missing acknowledgement subject filter caused publisher failures, open circuits, and dead-lettered acknowledgements. An idempotent stream upgrade and regression tests resolved the failure. |

## When to Use

Use this rule for these conditions:

- A service publishes events, control messages, and acknowledgements through JetStream, and the broker is connected when a publish fails with `No responders available for request`.
- A durable stream exists and covers data subjects, but it omits an acknowledgement or reply subject family.
- Acknowledgement publishes fail while ordinary event publishes succeed, or a publisher circuit breaker opens and a dead-letter queue collects acknowledgement messages.
- A service must update a pre-existing stream without deleting retained messages or unrelated settings.
- A test must prove that both a fresh stream and an upgraded stream retain and deliver the acknowledgement subject.

## Verified Workflow

### Quick Reference

```text
# A JetStream publish succeeds only when one stream subject filter matches the subject.
# Include all published families, including replies and acknowledgements.
service.events.>
service.control.>
service.acks.>

# Existing stream upgrade:
#   1. Read the current stream configuration.
#   2. Add each missing required subject filter.
#   3. Update the stream only when the subject set changed.
#   4. Preserve storage, retention, limits, and deduplication settings.
```

### Suggested Approach

1. Enumerate every subject family that the publishing code can emit. Include events, control messages, acknowledgements, replies, and errors. For each family, record the stream that must capture it. Do not inspect only the primary data subject.

2. Compare each family with the stream subject filters. A wildcard or exact filter must match each published subject. Add the missing acknowledgement family, for example a family wildcard that covers the complete reply subject space.

3. Add the missing filter to the stream definition. Confirm that the durable publish helper maps the acknowledgement prefix to the same stream. A helper that returns false for an unknown prefix can hide the missing configuration.

4. Make stream startup safe for both a new broker and an existing broker. On a new broker, create the stream with all required filters. On an existing broker, fetch the stream configuration, append each missing required filter, preserve all other stream settings, and call the stream update operation only when the subject set changed. Do not stop after the stream-exists result. Do not delete and recreate the stream.

5. Propagate a failed stream update. A void initializer that logs an update failure lets the service start with broken acknowledgement retention. Return a failure or keep a durable retry record so the owning boundary can recover.

6. Distinguish the failure causes. A healthy connection plus `No responders available for request` on publish points to missing stream subject coverage. A disconnected broker or failed connection points to transport recovery. Do not treat acknowledgement publish failures as harmless. A receiver that retains its journal until acknowledgement can stall while acknowledgements enter the dead-letter queue.

7. Test a fresh broker. Start an isolated broker with file storage. Run stream initialization. Publish an acknowledgement with the normal publish method and with the durable publish method. Read the retained message by subject. Assert that the stream subject set contains the acknowledgement filter.

8. Test the upgrade path. Create an isolated stream with the old subject set and with the same storage, retention, limit, and deduplication policy that the service expects. Seed one retained message. Run the initializer. Assert that the stream subject set now includes the new filter, the old message remains, and the other stream settings are unchanged. Publish and read back an acknowledgement. If the fixture uses a different stream policy, the durable publish check can fail for an unrelated policy mismatch.

9. Verify the live recovery. After the existing stream gains the missing filter, wait for the next publish attempt or circuit probe. Confirm that the acknowledgement publish succeeds, the circuit closes, and new acknowledgement failures stop entering the dead-letter queue. Keep the code migration and regression tests so a later stream re-creation does not restore the defect.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Treat an acknowledgement publish failure as a broker outage | Let the normal retry loop and circuit breaker recover the publish | The broker stayed connected and event publishes succeeded. No stream matched the acknowledgement subject, so every retry failed, the circuit opened, and acknowledgements were dead-lettered. | Check subject-to-stream coverage before you classify a publish failure as transport failure. |
| Add the filter only to new stream creation | Create the full stream configuration for fresh brokers | Existing brokers returned a stream-exists result and retained their old subject filters. A fresh-stream-only fix left the live failure in place. | Fetch the existing stream configuration and add missing filters with an idempotent update. |
| Fix only the live broker with a manual stream update | Add the acknowledgement filter to the running stream | The immediate failure stopped, but a re-created stream or a different deployment could lose the filter. | Put the filter and upgrade path in code, and add fresh-stream and upgrade tests. |
| Recreate the stream to apply a new filter | Delete the stream and create it again with the full subject set | Recreation discards retained messages and can race with active publishers and consumers. | Update the existing stream configuration and preserve retained state. |

## Results & Parameters

### Configuration

```yaml
required_stream_subjects:
  - "service.events.>"
  - "service.control.>"
  - "service.acks.>"
upgrade_policy:
  fresh_stream: create_with_complete_subject_set
  existing_stream: add_missing_subjects_and_preserve_settings
  update_only_when_changed: true
publish_routing:
  events: service_stream
  control: service_stream
  acknowledgements: service_stream
verification_matrix:
  - fresh_stream
  - preexisting_stream_with_old_subjects
  - normal_publish
  - durable_publish
  - retained_message_readback
```

### Expected Output

- The stream configuration contains every required subject family, including the acknowledgement filter.
- Normal and durable acknowledgement publishes return success.
- A retained acknowledgement message is readable from the stream.
- An upgraded stream keeps its old retained messages and unrelated settings.
- The live circuit closes after the next successful acknowledgement publish, and no new acknowledgement failures enter the dead-letter queue.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Local isolated broker | Fresh stream and pre-existing old-subject stream checks | Broker client compiled against a pinned JetStream client library; normal and durable acknowledgement publishes succeeded and retained messages read back. See [notes](./nats-jetstream-ack-subject-stream-coverage.notes.md). |
| Live multi-node deployment | Acknowledgement publish failures with an open circuit | After the existing stream subject filter was extended, the next acknowledgement publish succeeded and the circuit closed. See [notes](./nats-jetstream-ack-subject-stream-coverage.notes.md). |

## References

- [NATS JetStream jsErrCode stream-exists misclassification](./nats-jetstream-jserrcode-stream-exists-misclassification.md)
- [NATS subscriber ack at-most-once design](./nats-subscriber-ack-atmost-once-design.md)
- [Testing JetStream flaky stream state leak](./testing-jetstream-flaky-stream-state-leak.md)
- [NATS JetStream streams](https://docs.nats.io/nats-concepts/jetstream/streams)
