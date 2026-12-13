# System Design and Architecture

## A repeatable framework

Use this sequence in every system-design interview:

1. Clarify users, actions, scale, and latency.
2. Define functional and non-functional requirements.
3. Estimate traffic and storage.
4. Define APIs and data models.
5. Draw a high-level architecture.
6. Identify bottlenecks and failure modes.
7. Add scaling, reliability, security, and observability.
8. Discuss trade-offs and a staged rollout.

## Requirements before technology

Do not begin with Kafka, Kubernetes, or Redis. First answer:

- What must be correct?
- What may be eventual?
- What is the expected peak?
- Which operation is latency-sensitive?
- What failures are unacceptable?

## Capacity estimation

Use round numbers and state assumptions:

```text
100 million requests/day
= ~1,157 requests/second average
= ~3,500 requests/second at 3x peak
```

Then estimate payload size, storage growth, and bandwidth. The goal is reasoning, not perfect arithmetic.

## Common components

| Component | Purpose |
|---|---|
| Load balancer | route traffic and terminate TLS |
| API tier | validation, auth, application logic |
| Cache | reduce repeated reads and downstream load |
| Database | durable source of truth |
| Queue | decouple producers and consumers |
| Object storage | large immutable files |
| Search index | flexible text and filtering |
| Observability | logs, metrics, traces, alerts |

## Reliability patterns

- Replicate critical data.
- Use health checks and graceful shutdown.
- Apply retries with bounded backoff and jitter.
- Use idempotency keys.
- Add circuit breakers and bulkheads.
- Define timeouts for every dependency.
- Partition by a stable key.
- Keep a dead-letter path for poison messages.

## Consistency

Choose consistency based on the consequence of stale or conflicting data:

- Payments and inventory require strong invariants.
- Feed timelines and analytics can tolerate eventual consistency.
- Cache entries can be stale for a bounded period.

## Practice case

Design a URL shortener:

1. Estimate writes and reads.
2. Define redirect and creation APIs.
3. Choose a key-generation strategy.
4. Add cache and database.
5. Explain collision handling.
6. Explain analytics and deletion.
7. Explain multi-region failure.

## Strong answer signals

- You clarify before designing.
- You explain why components exist.
- You identify the first bottleneck.
- You discuss failure and recovery.
- You state a trade-off instead of presenting one "best" answer.
