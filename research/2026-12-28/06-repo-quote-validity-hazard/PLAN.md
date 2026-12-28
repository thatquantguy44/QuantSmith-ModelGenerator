# Repo firm-quote validity and execution timing

Q27-06 | A — Securities Finance | US Treasury repo RFQ

## Architecture and contract
Adapter repo_quote_validity_hazard.ingest maps Aggregate repo rates are context only, not RFQ histories or executable offers. into timestamped records; separate licensed adapter for Timestamped executable quotes where licensed; permissioned Firm/indicative flags, quote lifecycle, accept/reject and approved workflow logs stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: min_j E[C_j*I(fill)+(C_alt+penalty)*I(no fill)]; P(fill|age,size,tenor,market) via survival; C dollars for same notional/horizon, age measured from actual quote receipt; size <= firm quote size, current validity required.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: At RFQ decision before quote expires; do not use eventual execution status as feature.
Implement baseline Lowest displayed eligible rate at decision first, then Competing-risk quote expiration/rejection survival. Challenger Conservative policy evaluation with logged propensities and market regimes only after simple model survives holdout; otherwise stop. Domain-specific failure: Quote canceled before decision must be excluded even if price remains in screen cache.
Data acquisition, schema validation and real runtime remain BLOCKED.
