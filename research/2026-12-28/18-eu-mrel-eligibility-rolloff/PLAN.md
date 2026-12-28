# EU bank MREL eligibility roll-off and non-call spread

Q27-18 | B — Domestic & Global Markets | European bank senior nonpreferred credit

## Architecture and contract
Adapter eu_mrel_eligibility_rolloff.ingest maps EBA Dec 2 dashboard is aggregate and reports roll-over needs; not issuer-specific permission or holdings. into timestamped records; separate licensed adapter for Bond prospectuses, historical executable spreads, call notices; permissioned Optional approved credit portfolio and scenario limits stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: H_t=E_t-R_t; E_t=sum_i N_i I(eligible_i(t))+approved capital; R requirement in same currency/basis; for issuer decision model P(noncall_i)=logit(a+b*H_t+c*refinancing_cost+X); N nominal; eligibility and legal permission separately verified.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: At issuer disclosure or resolution authority publication; call announcement only once released.
Implement baseline Lagged spreads and years to call first, then Eligibility timeline plus hierarchical logistic hazard. Challenger Competing-risk call/refinance model with uncertainty in institution-level requirements only after simple model survives holdout; otherwise stop. Domain-specific failure: A bond eligible today falls below residual-maturity requirement before maturity; do not assume automatic redemption.
Data acquisition, schema validation and real runtime remain BLOCKED.
