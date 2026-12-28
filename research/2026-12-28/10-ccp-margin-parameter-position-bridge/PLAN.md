# Cleared SFT margin parameter-versus-position change attribution

Q27-10 | A — Securities Finance | US/EU cleared securities financing

## Architecture and contract
Adapter ccp_margin_parameter_position_bridge.ingest maps BIS transparency policy and public repo aggregates; not access to CCP calculator parameters. into timestamped records; separate licensed adapter for Authorized margin calculator access and market data; permissioned Portfolio snapshots, model parameter vintages, realized margin and approved scenario valuations stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: M(P,theta); phi_P=0.5*[M(P1,t0)-M(P0,t0)+M(P1,t1)-M(P0,t1)]; phi_theta=DeltaM-phi_P; P portfolio, theta approved parameter/model version. If counterfactual valuations unavailable return unidentified residual; same units and model scope.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: At margin publication using both archived parameter versions; no future parameter release in forecast.
Implement baseline Explain change using notional change only first, then Two-factor symmetric attribution and versioned margin adapter. Challenger Multi-factor Shapley bridge with bounded residuals and stress simulation only after simple model survives holdout; otherwise stop. Domain-specific failure: If old model executable unavailable, label residual rather than invent old valuation.
Data acquisition, schema validation and real runtime remain BLOCKED.
