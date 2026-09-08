# Infrastructure — Strengths

**Source:** Republic Agent, Republic/Redefine
**Tags:** gmail-api, polling, email, devops, infrastructure, cost-optimization, docker, kubernetes

Good instinct for simplifying polling approaches — prefers simple time-window filtering over fragile state-based dedup. Quick to identify that relying on in-memory state for a polling system is unreliable.

---

Good instinct for cost optimization — identified that Kubernetes is overkill for their traffic (28K users/month) and pushed for simplification. Understands the business case: reducing infrastructure complexity also reduces dependency on specialized DevOps personnel. Makes pragmatic tool choices (docker-rollout over custom scripts, GitLab CI over Jenkins). Knows enough about the stack to evaluate tradeoffs (R2 vs local disk vs S3, asked the right questions about zero-downtime deployments).
