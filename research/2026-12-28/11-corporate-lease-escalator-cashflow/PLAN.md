# US operating-lease CPI escalator exposure

Q27-11 | B — Domestic & Global Markets | US retail and logistics equities/credit

## Architecture and contract
Adapter corporate_lease_escalator_cashflow.ingest maps EDGAR filings available; clause granularity and issuer coverage uncertain, XBRL alone insufficient. into timestamped records; separate licensed adapter for Issuer estimates and historical equity/credit prices; permissioned Optional approved portfolio exposure for shadow decisions stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: DeltaRent_s=sum_b A_b r_b [clip(beta_b*pi_s,floor_b,cap_b)]*eligible_fraction_b; A area, r base rent per area, beta CPI linkage, pi inflation, floors/caps contractual growth, fraction reset within horizon. Fixed and variable components separate; no assumed clause when absent.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: At first filing dissemination; next-quarter forecasts exclude later lease revisions and CPI releases.
Implement baseline Lagged rent expense and headline CPI first, then Evidence-backed lease cohort cash-flow bridge. Challenger Partial-ID hierarchical panel with reset and cap/floor uncertainty only after simple model survives holdout; otherwise stop. Domain-specific failure: Fixed rent with no CPI clause must not be labeled floating; unknown cap returns interval.
Data acquisition, schema validation and real runtime remain BLOCKED.
