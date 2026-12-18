# Parameterized research prompt — Index Dividend Futures Declaration-to-Settlement Bridge
**QMG-20261218-17 | B — Domestic/global quantitative research | US index derivatives | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, US index derivatives
DECISION: Distinguish realized dividend points, declared and undeclared cash flows.
H1: Reduce settlement forecast MAE 10% versus seasonal baseline, no increase in hedge ES.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: index members,divisor,declaration/ex-date,ordinary flag,contract calendar,quote; freeze announcement and membership as-of
FORMULATION: D_T=D_realized,t+Σ_i w_it d_i; w shares/divisor exposure, d eligible remaining ordinary dividend dollars. min_x Var(D_T−x F_T)+cost with liquidity and margin bounds.
BASELINE: trailing seasonal dividend growth
CANDIDATE: declared point bridge plus issuer hazard
ADVANCED: hierarchical suspension and hedge optimization
EVAL: settlement MAE, hedge RMSE, ES; special dividend/rebalance
RISK: membership and executable history licensing; declared dividends can change
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
