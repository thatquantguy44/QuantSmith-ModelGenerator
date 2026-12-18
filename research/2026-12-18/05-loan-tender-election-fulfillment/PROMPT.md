# Parameterized research prompt — Voluntary Tender Election Fulfillment on Open Loans
**QMG-20261218-05 | A — Securities finance | US/EU equity lending | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, US/EU equity lending
DECISION: Fulfill owner-authorized elections before cutoff without overriding rights.
H1: Reduce weighted unmet eligible elections 10%, zero unauthorized instructions.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: election,loan,owner authorization,option,cutoff,return ack,settlement; proration only when released; decisions before approved deadline
FORMULATION: min Σ_o p_o u_o+Σ_or c_r x_or; Σ_r x_or+u_o=D_o; D election shares, x feasible settled shares, u unmet, p opportunity loss; route capacity and owner rights hard.
BASELINE: first-come recall
CANDIDATE: deadline min-cost flow
ADVANCED: stochastic completion and tender proration
EVAL: weighted unmet, expense, deadlines; revoked election and revised cutoff
RISK: tender eligibility and acceptance distinct; no overrides
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
