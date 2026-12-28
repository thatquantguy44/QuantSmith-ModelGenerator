# Taiwan export orders production-location bridge

Q27-15 | B — Domestic & Global Markets | Taiwan macro and Asian electronics equities

## Hypothesis
10% lower three-month industrial production RMSE versus raw orders; sector holdout stability.

## Formulation
D_t=sum_s O_s,t*w_s,v; O product-sector order value, w latest published domestic production share in [0,1]; foreign component O-D. Predict industrial output growth with distributed lags; no firm allocation from aggregate shares.

REQ-Q27-15-01: implement Frozen-vintage production-location weighted orders against Aggregate export orders growth.
REQ-Q27-15-02: enforce Use survey only after June 30 2026 publication or earlier respective vintage; monthly orders at actual release.
REQ-Q27-15-03: reproduce A new production share cannot be applied to prior decision vintages.
NFR-Q27-15-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-15-01: 10% lower three-month industrial production RMSE versus raw orders; sector holdout stability.
AC-Q27-15-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: MOEA annual survey reports production geography; monthly sector order and output history still to collect. Licensed: Issuer segment revenue and historical equity returns. Permissioned: Optional approved exposure for risk decisions.
Risks: Backfilling new annual weights, selection of surviving manufacturers, orders canceled.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 105; annual benefit 90 net of incremental execution frictions, launch delay 5 months; driver $180m monitored exposure x 5 bp hypothetical decision value. Undiscounted ROI = (B*(24-d)/12-C)/C = +35.7%; at 50% benefit -32.1%; zero benefit -100%; break-even annual benefit 66.3k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
