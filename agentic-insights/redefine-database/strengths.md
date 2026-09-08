# Redefine Database — Strengths

**Source:** Republic-Agent
**Tags:** redefine, database, payments, operations

Has deep operational knowledge of the Redefine payment platform internals — understands the full payment lifecycle:

1. `RENEW_SUBSCRIPTION` → `RECURRENT_PAYMENT` → `PAYMENT_STATUS_CHANGED` → `MAKE_PAYMENT_SLIP`

Knows the distinction between `amount` (RUB) and `currency_amount` (subscription currency), and actively monitors `audit_log` for system health.

Maintains detailed mental model of all key Redefine DB tables:
- `user`
- `subscription`
- `payment_transaction`
- `payment_method`
- `subscription_price`
- `read_stats`
- `audit_log`
