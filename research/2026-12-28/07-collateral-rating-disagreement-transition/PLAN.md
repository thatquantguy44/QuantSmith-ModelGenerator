# Split-rating collateral eligibility transition

Q27-07 | A — Securities Finance | US/EU corporate bond collateral

## Architecture and contract
Adapter collateral_rating_disagreement_transition.ingest maps Public filings and aggregate repo context; no validated multi-agency historical rating series. into timestamped records; separate licensed adapter for Timestamped rating announcements, bond prices, eligibility feeds; permissioned Approved agency mapping rule, collateral holdings and substitution costs stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: min_x c*x+E[p*(R-V_s(x))_+]; V_s=sum_i q_i v_i h_i^adj I(approved_rule(ratings_i,s)); x replacements; q quantity, v price, h^adj haircut multiplier, R required value; eligible substitutes, issuer limits and coverage mandatory.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: At rating notification or daily review after actual release; withdrawn ratings retain explicit unknown status.
Implement baseline Current approved composite rating only first, then Ordered rating transition model with disagreement features. Challenger Multi-agency correlated transition scenarios and robust replacement allocation only after simple model survives holdout; otherwise stop. Domain-specific failure: Two agencies disagree and mandate uses lower rating; engine must obey mandate not average.
Data acquisition, schema validation and real runtime remain BLOCKED.
