# Live Coding Interviews (Billing Domain) — Strengths

**Source:** Jobbing
**Tags:** interview-prep, insify, python, billing, code-review, self-assessment

**Very strong at requirements elicitation before coding.** In a 45-min mock (Insify billing round) he asked unprompted about:

- Money precision (integer cents)
- Rounding mode (ROUND_HALF_UP)
- Inclusive/exclusive policy term boundaries
- Whether the premium change could be negative

All of which are exactly what a payments team is listening for.

**Pushes back on the interviewer's business logic.** Argued that a mid-month change shouldn't disturb the customer's billing cycle — senior behaviour. The pushback was wrong only because he'd collapsed accrual and collection into one concept.

**Clean, readable decomposition.** The top-level function reads as the algorithm, with three named helpers under it.

**Fixes fast and correctly** once a defect is pointed at.
