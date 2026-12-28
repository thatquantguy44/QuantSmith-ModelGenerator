# India RBI forward FX maturity-wall and hedge risk

Q27-12 | B — Domestic & Global Markets | India INR and local rates

## Architecture and contract
Adapter india_rbi_forward_maturity_wall.ingest maps RBI describes monthly outstanding forward maturity buckets; actual execution/roll dates unavailable. into timestamped records; separate licensed adapter for Timestamped INR spot/forward executable spreads and volatility; permissioned Approved hedge book optional for shadow allocation stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: z_t=(S_short,<=1m - S_long,<=1m)/max(reserves_t,epsilon); Q_tau(|r_INR,t+h|)=a+b*z_t+c*X_t; S USD forward sale/purchase stocks (positive magnitudes), reserves in USD, r INR return; do not equate net forward stock with imminent cash settlement.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: At monthly bulletin publication, not reference month-end; daily hold-last-vintage features.
Implement baseline Lagged INR volatility, spot intervention and rates first, then Release-aligned quantile panel/time-series model. Challenger State-space maturity roll-down with unknown new trades bounded only after simple model survives holdout; otherwise stop. Domain-specific failure: A large long forward position must reverse the signed pressure measure, not be treated as sale.
Data acquisition, schema validation and real runtime remain BLOCKED.
