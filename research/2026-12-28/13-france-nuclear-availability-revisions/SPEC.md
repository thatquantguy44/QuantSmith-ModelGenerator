# French nuclear availability revision and power hedge

Q27-13 | B — Domestic & Global Markets | France and adjacent European power markets

## Hypothesis
10% lower forward spread MAE on held-out winters; 5% lower hedge RMSE after spreads.

## Formulation
z_t,h=sum_u [A_u,t(h)-A_u,t-1(h)]; spread_h=a+b*z_t,h+c*load_forecast+d*fuel+e; A expected MW per unit for delivery h, aggregate comparable MW; hedge size constrained by approved exposure and executable liquidity.

REQ-Q27-13-01: implement Release-aligned availability revision local projections against Seasonal spread plus lagged actual nuclear generation.
REQ-Q27-13-02: enforce At first publication of unit availability notice; delivered generation only becomes label after delivery.
REQ-Q27-13-03: reproduce An outage extension announced after decision cannot alter earlier forecast.
NFR-Q27-13-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-13-01: 10% lower forward spread MAE on held-out winters; 5% lower hedge RMSE after spreads.
AC-Q27-13-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: RTE public generation is verified; archival timestamped planned availability messages remain an acquisition gate. Licensed: Forward power quotes, outage announcement archive if licensed, fuel/CO2 curves. Permissioned: Optional approved utility hedge exposure.
Risks: Using actual outage duration as feature, missing canceled notices, correlated weather.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 140; annual benefit 95 net of incremental execution frictions, launch delay 7 months; driver $190m annual eligible hedge turnover x 5 bp net. Undiscounted ROI = (B*(24-d)/12-C)/C = -3.9%; at 50% benefit -51.9%; zero benefit -100%; break-even annual benefit 98.8k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
