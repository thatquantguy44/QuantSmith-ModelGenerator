# VIX settlement SOQ versus opening-index hedge basis

Q27-19 | B — Domestic & Global Markets | US volatility derivatives

## Hypothesis
10% lower settlement basis pinball loss; cost-adjusted hedge RMSE improvement at equal margin.

## Formulation
b_t=SOQ_t-VIX_open,t; Q_tau(b_t|X_pre)=a+b*X_pre; X pre-settlement option quote coverage/spreads and term structure; hedge x minimizes E[(L_s-x H_s)^2]+c|x| subject to approved positions and margin. Settlement prices labels only.

REQ-Q27-19-01: implement Pre-auction quantile basis model against Previous close or ordinary opening VIX forecast.
REQ-Q27-19-02: enforce Before settlement auction order cutoff; SOQ and ordinary open are later outcomes.
REQ-Q27-19-03: reproduce A delayed opening option may not have a pre-auction executable price; abstain instead of forward fill.
NFR-Q27-19-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-19-01: 10% lower settlement basis pinball loss; cost-adjusted hedge RMSE improvement at equal margin.
AC-Q27-19-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: Cboe publishes settlement series and methodology; executable pre-auction option quotes remain licensed. Licensed: Timestamped SPX options, VIX futures, auction order and opening quote histories. Permissioned: Approved hedge exposure and order limits for shadow validation.
Risks: Using opening constituents or final strike set not observable at decision; expiries missing.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 145; annual benefit 80 net of incremental execution frictions, launch delay 7 months; driver $160m annual eligible hedge turnover x 5 bp net. Undiscounted ROI = (B*(24-d)/12-C)/C = -21.8%; at 50% benefit -60.9%; zero benefit -100%; break-even annual benefit 102.4k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
