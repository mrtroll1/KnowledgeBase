# Live Coding Interviews (Billing Domain) — Weaknesses

**Source:** Jobbing
**Tags:** interview-prep, insify, python, billing, code-review, self-assessment

**Writes function signatures before tracing the data flow,** then discovers the parameters don't carry what the body needs. In the mock:

- `determine_debt(days_covered, old, new)` had no denominator for the pro-rata
- `split_amount(...)` was never handed the instalment list
- The first draft silently computed a €300 annual uplift as 82 cents, because `days_covered` was accepted as a parameter and then never used

**Writes the whole solution without running anything.** Four functions, zero executions — so a `timedelta + int` TypeError and the unused-parameter bug both surfaced only at the end. More costly than the signature issue itself.

**States an intent and doesn't carry it through.**

- Said he would not mutate the input, then wrote `installements.copy()` (shallow — same dataclass objects) and mutated in place
- Asked about inclusive dates, was told 365 not 364, then wrote an exclusive day difference

**Theory doesn't transfer to the first pass.** Knows the remainder-loss trap in cent splitting (has drilled it) but still wrote round-then-multiply initially.

**Question time isn't overlapped with typing.** Spent ~10 of 45 minutes on questions before typing a line. The questions were good but should have been asked with code already on screen.

**Test design skips the invariant that matters most in billing** — that the adjusted instalments sum exactly to the correct total premium.
