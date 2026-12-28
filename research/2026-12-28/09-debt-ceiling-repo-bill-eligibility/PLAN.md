# Debt-ceiling bill maturity collateral substitution premium

Q27-09 | A — Securities Finance | US Treasury bill repo / money markets

## Architecture and contract
Adapter debt_ceiling_repo_bill_eligibility.ingest maps Auction metadata and aggregate repo rates; Fed 2017 paper studies cash bill yields, not proposed repo acceptance effect. into timestamped records; separate licensed adapter for Issue-level repo rates, timestamped eligible collateral lists; permissioned Approved quote and collateral acceptance observations for execution test stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: y_it=alpha_i+gamma_t+beta*p_it+theta X_it+e_it; p_it scenario probability maturity falls in contemporaneously published X-date window; y issue repo spread versus matched bills or acceptance indicator. p in [0,1], predefine windows, no actual X-date hindsight.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: At quote or daily risk review using then-published X-date projections only; OFR after published lag.
Implement baseline GC rate and residual maturity first, then Matched bill panel with date fixed effects. Challenger Partial-ID event study with X-date intervals and episode holdouts only after simple model survives holdout; otherwise stop. Domain-specific failure: A bill maturity inside later revised window but outside then-known window must not be relabeled.
Data acquisition, schema validation and real runtime remain BLOCKED.
