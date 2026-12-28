# India RBI forward FX maturity-wall and hedge risk

Q27-12 | B — Domestic & Global Markets | India INR and local rates

## Hypothesis
10% lower one-month tail pinball loss; cost-adjusted hedge RMSE improvement without higher gross exposure.

## Formulation
z_t=(S_short,<=1m - S_long,<=1m)/max(reserves_t,epsilon); Q_tau(|r_INR,t+h|)=a+b*z_t+c*X_t; S USD forward sale/purchase stocks (positive magnitudes), reserves in USD, r INR return; do not equate net forward stock with imminent cash settlement.

REQ-Q27-12-01: implement Release-aligned quantile panel/time-series model against Lagged INR volatility, spot intervention and rates.
REQ-Q27-12-02: enforce At monthly bulletin publication, not reference month-end; daily hold-last-vintage features.
REQ-Q27-12-03: reproduce A large long forward position must reverse the signed pressure measure, not be treated as sale.
NFR-Q27-12-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-12-01: 10% lower one-month tail pinball loss; cost-adjusted hedge RMSE improvement without higher gross exposure.
AC-Q27-12-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: RBI describes monthly outstanding forward maturity buckets; actual execution/roll dates unavailable. Licensed: Timestamped INR spot/forward executable spreads and volatility. Permissioned: Approved hedge book optional for shadow allocation.
Risks: Intervention endogeneity, revised data and sign/maturity mismatches.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 125; annual benefit 100 net of incremental execution frictions, launch delay 5 months; driver $200m eligible hedge turnover x 5 bp assumed net value. Undiscounted ROI = (B*(24-d)/12-C)/C = +26.7%; at 50% benefit -36.7%; zero benefit -100%; break-even annual benefit 78.9k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
