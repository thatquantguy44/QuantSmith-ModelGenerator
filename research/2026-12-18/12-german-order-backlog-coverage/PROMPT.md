# Parameterized research prompt — German Unfilled Order Coverage and Industrial Revenue
**QMG-20261218-12 | B — Domestic/global quantitative research | Germany/EU industrial equities | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, Germany/EU industrial equities
DECISION: Estimate backlog conversion rather than assume new orders become revenue.
H1: Improve next-quarter revenue-growth MAE 10% beyond new orders and production.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: sector,month,release,backlog,turnover,orders,price adjustment,vintage; join release time to next session; prior issuer exposures
FORMULATION: K=B/max(Y,ε); B backlog and Y turnover in compatible units or official months-of-orders; ΔB=N−F−C+u only for compatible levels, N new orders, F fulfilled, C cancellations, u residual.
BASELINE: lagged orders and production
CANDIDATE: mixed-frequency distributed lag
ADVANCED: state-space latent conversion residual
EVAL: MAE, sector holdout; incompatible units and future revisions
RISK: indices not additive; residual is not observed cancellations
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
