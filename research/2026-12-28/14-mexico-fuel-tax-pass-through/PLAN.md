# Mexico fuel excise stimulus and inflation pass-through

Q27-14 | B — Domestic & Global Markets | Mexico macro, local inflation-linked rates and FX

## Architecture and contract
Adapter mexico_fuel_tax_pass_through.ingest maps Official decree for Dec 5–11 confirms grade-specific stimulus and rates; full vintage archive and CPI inputs still to assemble. into timestamped records; separate licensed adapter for Local inflation swap/bond executable quotes, wholesale fuel series if licensed; permissioned Optional approved inflation hedge limits stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: net_tax_t=statutory_IEPS_t-stimulus_t; Delta p_t=a+b Delta wholesale_t+c Delta net_tax_t+d FX_t+e; all pesos/liter on matching fuel grade; estimate CPI contribution via then-published weights, not assume full pass-through.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: At gazette publication, effective date separately tracked; CPI only after actual release.
Implement baseline Oil/FX and lagged headline inflation first, then Distributed lag by fuel grade and region. Challenger State-dependent local projections with policy response endogeneity checks only after simple model survives holdout; otherwise stop. Domain-specific failure: Diesel stimulus must not be applied to gasoline or wrong effective week.
Data acquisition, schema validation and real runtime remain BLOCKED.
