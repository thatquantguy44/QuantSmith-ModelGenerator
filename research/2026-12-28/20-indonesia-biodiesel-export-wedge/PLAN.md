# Indonesia biodiesel mandate palm oil exportable surplus

Q27-20 | B — Domestic & Global Markets | Indonesia / Malaysian palm oil, global edible-oil and commodity FX risk

## Architecture and contract
Adapter indonesia_biodiesel_export_wedge.ingest maps USDA Aug 5 2026 GAIN report describes B50 and forecasts domestic use; forecast is not realized demand. into timestamped records; separate licensed adapter for Executable palm/soy oil futures, freight and FX prices; permissioned Optional approved commodity hedge limits stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: X_s=max(0,Q_s+S0_s-Food_s-Other_s-B_s/k_s-S1_s); B biodiesel liters actually produced, k liters per tonne feedstock, Q production, S stocks, all other terms tonnes; X exportable surplus bound, not actual exports; constrain all flows nonnegative and physically feasible.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: At publication of policy or USDA report; monthly actual consumption/catch-up data only after release.
Implement baseline Seasonal production and export growth first, then Vintage material-balance scenario model. Challenger Stochastic policy compliance, subsidy and substitution model only after simple model survives holdout; otherwise stop. Domain-specific failure: Mandate is 50% but realized blend lower: model must not force announced demand.
Data acquisition, schema validation and real runtime remain BLOCKED.
