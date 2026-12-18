# Parameterized research prompt — Tiered Securities-Loan Fee Schedule Marginal Economics
**QMG-20261218-10 | A — Securities finance | US/EU lending | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, US/EU lending
DECISION: Optimize eligible volume subject to marginal versus all-volume rate schedules.
H1: Improve modeled net contribution 5%, detect all seeded boundary errors.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: schedule,scope,volume units,tiers,rule type,effective version,balances; freeze before allocation; final realized volumes only outcome
FORMULATION: R(Q)=Σ_k f_k max(0,min(Q,b_k)−b_{k−1})Δ (marginal) or Q f_{k(Q)}Δ (all-volume); Q eligible balance, b thresholds, f fee, Δ year fraction; q≤available.
BASELINE: flat mean fee
CANDIDATE: piecewise fee ledger and allocation
ADVANCED: stochastic-demand MILP with tier cliffs
EVAL: marginal contribution and exact reconciliation; boundary, all-volume drop, overlap
RISK: hypothetical structures; scope and legal approval critical
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
