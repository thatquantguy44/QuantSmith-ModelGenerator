# Parameterized research prompt — Municipal Tax-Equivalent Crossover Curve
**QMG-20261218-16 | B — Domestic/global quantitative research | US munis/Treasuries | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, US munis/Treasuries
DECISION: Estimate mandate-specific tax-adjusted relative value with credit/call/liquidity controls.
H1: Reduce cost-adjusted relative-value forecast error 10% vs nominal ratio.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: CUSIP,trade time,yield convention,call schedule,tax status,curve,bid/ask; known terms and quotes only; no future corrections
FORMULATION: g(τ)=y_m−(1−τ)y_T−a; tax-exempt yield y_m, matched taxable yield y_T, effective tax τ, credit/liquidity/call adjustment a in yield units; matched risk constraints.
BASELINE: nominal muni/Treasury ratio
CANDIDATE: matched key-rate/call-adjusted curve
ADVANCED: robust after-tax utility optimization
EVAL: net yield error, tracking risk, turnover; AMT/taxable munis and call fixtures
RISK: tax rates heterogeneous; public trades not executable quotes
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
