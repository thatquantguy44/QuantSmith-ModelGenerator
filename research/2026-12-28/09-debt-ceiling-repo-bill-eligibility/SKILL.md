---
name: debt-ceiling-repo-bill-eligibility
description: Evaluate debt-ceiling bill maturity collateral substitution premium with point-in-time inputs and explicit falsification.
---

# Debt-ceiling bill maturity collateral substitution premium

Q27-09 | A — Securities Finance | US Treasury bill repo / money markets

1. Resolve decision and units: y_it=alpha_i+gamma_t+beta*p_it+theta X_it+e_it; p_it scenario probability maturity falls in contemporaneously published X-date window; y issue repo spread versus matched bills or acceptance indicator. p in [0,1], predefine windows, no actual X-date hindsight.
2. Load public references; document Auction metadata and aggregate repo rates; Fed 2017 paper studies cash bill yields, not proposed repo acceptance effect. and never substitute aggregates for missing granular labels.
3. Freeze cutoff: At quote or daily risk review using then-published X-date projections only; OFR after published lag.
4. Build GC rate and residual maturity, then Matched bill panel with date fixed effects; optional Partial-ID event study with X-date intervals and episode holdouts.
5. Replay A bill maturity inside later revised window but outside then-known window must not be relabeled. and check Revised X-date forecasts, small number of episodes, endogenous policy timing.
6. Apply gate 10% lower issue-spread MAE in held-out debt-limit episode; otherwise inconclusive, no causal claim without pretrend/placebo support. Return evidence manifest, metrics, costs, failed tests and abstentions. Do not declare deployment or benefits. BLOCKED: implementation and rights.
