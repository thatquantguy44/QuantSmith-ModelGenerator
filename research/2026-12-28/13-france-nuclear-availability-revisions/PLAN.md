# French nuclear availability revision and power hedge

Q27-13 | B — Domestic & Global Markets | France and adjacent European power markets

## Architecture and contract
Adapter france_nuclear_availability_revisions.ingest maps RTE public generation is verified; archival timestamped planned availability messages remain an acquisition gate. into timestamped records; separate licensed adapter for Forward power quotes, outage announcement archive if licensed, fuel/CO2 curves; permissioned Optional approved utility hedge exposure stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: z_t,h=sum_u [A_u,t(h)-A_u,t-1(h)]; spread_h=a+b*z_t,h+c*load_forecast+d*fuel+e; A expected MW per unit for delivery h, aggregate comparable MW; hedge size constrained by approved exposure and executable liquidity.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: At first publication of unit availability notice; delivered generation only becomes label after delivery.
Implement baseline Seasonal spread plus lagged actual nuclear generation first, then Release-aligned availability revision local projections. Challenger Scenario dispatch with correlated outage durations and load uncertainty only after simple model survives holdout; otherwise stop. Domain-specific failure: An outage extension announced after decision cannot alter earlier forecast.
Data acquisition, schema validation and real runtime remain BLOCKED.
