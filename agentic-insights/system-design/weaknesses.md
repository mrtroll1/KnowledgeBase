# System Design / Distributed Systems — Weaknesses

**Source:** Jobbing / interview-prep/insify
**Tags:** system-design, interview-prep, insify, payments, distributed-systems, diagnostic

Diagnostic run 2026-09-01 ahead of an Insify system design round. Gaps are vocabulary and named patterns, not judgement.

## Absent entirely

- The outbox pattern and the dual-write problem
- All of DynamoDB — partition/sort keys, GSI, single-table design, conditional writes, Streams
- Transaction isolation levels and `SELECT FOR UPDATE` (knew them once, lost them)
- Jitter, DLQ, poison message, circuit breaker, bulkhead
- AWS Lambda and its 15-minute ceiling
- Reconciliation as a detective control

## Half-known, and therefore riskier

- **Idempotency framed as check-then-act** ("look up whether the key is in the DB") — missing the TOCTOU race and the need for a unique constraint plus a stored response.
- **Believes Kafka "takes locks" during consumption.** It actually assigns one partition per consumer, and offsets are progress markers, not locks.
- **Collapses eventual consistency and CQRS into read replicas alone.**
- **Remembers the term hot partition but not write sharding as the fix.**
- **States exactly-once as the intersection of at-least-once and at-most-once**, rather than "exactly-once delivery is impossible, exactly-once effect is what you build."

## Biggest practical risk — not knowledge at all

He has never done a system design interview or drawn architecture in front of people. His real operational scale is ~1000 MAU, which he needs to reframe by consequence rather than inflate.
