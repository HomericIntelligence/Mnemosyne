# pool-down-drains-donation-holders notes

Supporting evidence for the main entry. Generalized: hostnames, product and
cluster names, model names, job identifiers, and issue numbers are removed.

## Source session

- Date: 2026-12-17. Trigger: an operator asked to take one pool down, load
  another, and restart a third pool because requests hung.

## Observed sequence

1. The target pool had a recorded target of 25 replicas and 1 live replica.
   The rolling restart reported `waiting_for_steady_state` with `remaining: 25`.
   No replica was replaced.
2. The operator then ran a pool down and a pool up with one replica.
3. The pool down reached the serving floor donation job. Its daemon log
   recorded: "registration ... is draining; the daemon drains and exits". The
   scheduler canceled the job with a termination signal.
4. The pool up set the service state back to in service with one desired
   replica. The floor holder stayed not serving. The observed values were:
   live 0, `floor_holder_serving` 0, `floor_shortfall` 1, and 25 queued jobs.
5. A bounded request after the cycle returned HTTP 503 with a
   no-ready-replica error in about 2 s.

## Separate queue-timeout evidence

- One model returned HTTP 408 with a JSON body that named a scheduler queue
  timeout and the message "timed out waiting for an admission slot" after
  about 30 s. This is a queue decision, not a transport failure.
- Another model accepted connections and returned zero bytes for 30 s, 45 s,
  and 65 s probes, streaming and non-streaming, while the status record said
  serving with one live replica. The same model answered a small request in
  under 1 s when the queue had room. A serving record is not engine liveness.

## Limits

- The drained donation was not re-registered. The owner decision was pending.
- The per-class scheduler queue counters were private to the host that runs
  the serving process, so the queue depth was not read. The 408 body and the
  probe results are the evidence.
