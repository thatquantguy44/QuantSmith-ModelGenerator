# Parameterized research prompt — BIS Effective FX Weight Vintage Import-Cost Exposure
**QMG-20261218-20 | B — Domestic/global quantitative research | Multi-country including EM | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, Multi-country including EM
DECISION: Estimate import-cost FX exposure using predetermined import weights.
H1: Reduce six-month producer-price RMSE 10% versus broad NEER and lagged inflation.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: country,partner,weight vintage/release,FX,producer price release; prohibit weights based on future trade years; country holdout
FORMULATION: z_ct=Σ_j w_cj,v(t) Δlog(e_cjt); e local currency per partner currency, w latest available import weights ≥0 sum one; sign-consistent comparator; distributed pass-through lag.
BASELINE: published NEER + AR
CANDIDATE: frozen-weight panel distributed lag
ADVANCED: hierarchical time-varying pass-through with weight uncertainty
EVAL: RMSE, sign stability, country holdout; future weight and inverted FX tests
RISK: BIS weights reflect competition not importer-specific exposure; archived weights may be missing
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
