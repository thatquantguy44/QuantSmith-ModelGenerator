# VIX settlement SOQ versus opening-index hedge basis

Q27-19 | B — Domestic & Global Markets | US volatility derivatives

## Architecture and contract
Adapter vix_soq_opening_basis.ingest maps Cboe publishes settlement series and methodology; executable pre-auction option quotes remain licensed. into timestamped records; separate licensed adapter for Timestamped SPX options, VIX futures, auction order and opening quote histories; permissioned Approved hedge exposure and order limits for shadow validation stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: b_t=SOQ_t-VIX_open,t; Q_tau(b_t|X_pre)=a+b*X_pre; X pre-settlement option quote coverage/spreads and term structure; hedge x minimizes E[(L_s-x H_s)^2]+c|x| subject to approved positions and margin. Settlement prices labels only.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: Before settlement auction order cutoff; SOQ and ordinary open are later outcomes.
Implement baseline Previous close or ordinary opening VIX forecast first, then Pre-auction quantile basis model. Challenger Scenario option-strip replication with missing-opening and liquidity uncertainty only after simple model survives holdout; otherwise stop. Domain-specific failure: A delayed opening option may not have a pre-auction executable price; abstain instead of forward fill.
Data acquisition, schema validation and real runtime remain BLOCKED.
