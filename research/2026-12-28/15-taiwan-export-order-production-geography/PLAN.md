# Taiwan export orders production-location bridge

Q27-15 | B — Domestic & Global Markets | Taiwan macro and Asian electronics equities

## Architecture and contract
Adapter taiwan_export_order_production_geography.ingest maps MOEA annual survey reports production geography; monthly sector order and output history still to collect. into timestamped records; separate licensed adapter for Issuer segment revenue and historical equity returns; permissioned Optional approved exposure for risk decisions stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: D_t=sum_s O_s,t*w_s,v; O product-sector order value, w latest published domestic production share in [0,1]; foreign component O-D. Predict industrial output growth with distributed lags; no firm allocation from aggregate shares.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: Use survey only after June 30 2026 publication or earlier respective vintage; monthly orders at actual release.
Implement baseline Aggregate export orders growth first, then Frozen-vintage production-location weighted orders. Challenger Hierarchical measurement-error model with bounds on changing production shares only after simple model survives holdout; otherwise stop. Domain-specific failure: A new production share cannot be applied to prior decision vintages.
Data acquisition, schema validation and real runtime remain BLOCKED.
