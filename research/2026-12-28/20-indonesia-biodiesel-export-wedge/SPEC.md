# Indonesia biodiesel mandate palm oil exportable surplus

Q27-20 | B — Domestic & Global Markets | Indonesia / Malaysian palm oil, global edible-oil and commodity FX risk

## Hypothesis
10% lower quarterly export-volume MAE and 10% lower spread MAE if licensed; physical balance zero violations.

## Formulation
X_s=max(0,Q_s+S0_s-Food_s-Other_s-B_s/k_s-S1_s); B biodiesel liters actually produced, k liters per tonne feedstock, Q production, S stocks, all other terms tonnes; X exportable surplus bound, not actual exports; constrain all flows nonnegative and physically feasible.

REQ-Q27-20-01: implement Vintage material-balance scenario model against Seasonal production and export growth.
REQ-Q27-20-02: enforce At publication of policy or USDA report; monthly actual consumption/catch-up data only after release.
REQ-Q27-20-03: reproduce Mandate is 50% but realized blend lower: model must not force announced demand.
NFR-Q27-20-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-20-01: 10% lower quarterly export-volume MAE and 10% lower spread MAE if licensed; physical balance zero violations.
AC-Q27-20-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: USDA Aug 5 2026 GAIN report describes B50 and forecasts domestic use; forecast is not realized demand. Licensed: Executable palm/soy oil futures, freight and FX prices. Permissioned: Optional approved commodity hedge limits.
Risks: Assuming announced allocation equals blending, crop-year mismatch, double-counting stocks.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 125; annual benefit 80 net of incremental execution frictions, launch delay 6 months; driver $160m monitored commodity exposure x 5 bp annual decision value. Undiscounted ROI = (B*(24-d)/12-C)/C = -4.0%; at 50% benefit -52.0%; zero benefit -100%; break-even annual benefit 83.3k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
