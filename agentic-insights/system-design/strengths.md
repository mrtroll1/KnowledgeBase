# System Design / Distributed Systems — Strengths

**Source:** Jobbing / interview-prep/insify
**Tags:** system-design, interview-prep, insify, payments, distributed-systems, diagnostic

Diagnostic run 2026-09-01 ahead of an Insify system design round.

**Reasons about distributed systems from first principles even where he lacks the vocabulary.**

- **Derived the inbox pattern unprompted, without knowing its name.** Described it in full: persist raw webhook events without duplicates, don't act immediately, buffer a refund that arrives before its authorisation, resolve state later.
- **Produced the industry-standard shape for daily payment collection cold.** Cron enqueues rather than charges, workers consume the queue, webhooks carry results, declines are classified soft vs hard, soft failures get a `next_retry_date` and a retry cap, hard failures notify the customer.
- **Generated the canonical read-your-own-writes hazard himself** — read a stale balance from a replica, withdraw twice.

**Comfortable with:** idempotency keys, back-of-envelope QPS, leader/follower replication, partitioning as a concept.

**Honest about not knowing things.** Said plainly "never heard of it" and "what is Lambda?" rather than bluffing — the trait that makes coaching him fast.
