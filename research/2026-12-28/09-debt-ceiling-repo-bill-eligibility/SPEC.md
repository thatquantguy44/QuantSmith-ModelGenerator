# Debt-ceiling bill maturity collateral substitution premium

Q27-09 | A — Securities Finance | US Treasury bill repo / money markets

## Hypothesis
10% lower issue-spread MAE in held-out debt-limit episode; otherwise inconclusive, no causal claim without pretrend/placebo support.

## Formulation
y_it=alpha_i+gamma_t+beta*p_it+theta X_it+e_it; p_it scenario probability maturity falls in contemporaneously published X-date window; y issue repo spread versus matched bills or acceptance indicator. p in [0,1], predefine windows, no actual X-date hindsight.

REQ-Q27-09-01: implement Matched bill panel with date fixed effects against GC rate and residual maturity.
REQ-Q27-09-02: enforce At quote or daily risk review using then-published X-date projections only; OFR after published lag.
REQ-Q27-09-03: reproduce A bill maturity inside later revised window but outside then-known window must not be relabeled.
NFR-Q27-09-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-09-01: 10% lower issue-spread MAE in held-out debt-limit episode; otherwise inconclusive, no causal claim without pretrend/placebo support.
AC-Q27-09-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: Auction metadata and aggregate repo rates; Fed 2017 paper studies cash bill yields, not proposed repo acceptance effect. Licensed: Issue-level repo rates, timestamped eligible collateral lists. Permissioned: Approved quote and collateral acceptance observations for execution test.
Risks: Revised X-date forecasts, small number of episodes, endogenous policy timing.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 145; annual benefit 85 net of incremental execution frictions, launch delay 8 months; driver $425m eligible monitored exposure x 2 bp hypothetical annual value. Undiscounted ROI = (B*(24-d)/12-C)/C = -21.8%; at 50% benefit -60.9%; zero benefit -100%; break-even annual benefit 108.8k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
