# Parameterized research prompt — US Continuing-Lease Shelter Inflation Cohort Filter
**QMG-20261218-18 | B — Domestic/global quantitative research | US inflation and rates | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, US inflation and rates
DECISION: Model rent reset/sampling lags to improve duration risk estimates.
H1: Reduce six-month shelter forecast RMSE 10% versus AR and raw new-rent proxy.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: reference month,first release,CPI rent/OER,proxy vintage; monthly decisions after release; freeze lag weights before holdout
FORMULATION: π_t=Σ_{k=0}^K w_k n_{t−k}+ε_t; weights nonnegative sum one, n new/renewal rent proxy; approximation not exact BLS formula.
BASELINE: AR(3) and raw new-rent proxy
CANDIDATE: nonnegative distributed lag
ADVANCED: latent lease-reset state-space model
EVAL: six-month RMSE, coverage; release delay and regime breaks
RISK: new renters not continuing renters; seasonal adjustment revisions
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
