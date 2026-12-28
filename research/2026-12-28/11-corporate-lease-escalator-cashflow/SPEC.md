# US operating-lease CPI escalator exposure

Q27-11 | B — Domestic & Global Markets | US retail and logistics equities/credit

## Hypothesis
10% lower next-year rent cash-flow MAE at >=60% issuer coverage; 98% clause extraction precision.

## Formulation
DeltaRent_s=sum_b A_b r_b [clip(beta_b*pi_s,floor_b,cap_b)]*eligible_fraction_b; A area, r base rent per area, beta CPI linkage, pi inflation, floors/caps contractual growth, fraction reset within horizon. Fixed and variable components separate; no assumed clause when absent.

REQ-Q27-11-01: implement Evidence-backed lease cohort cash-flow bridge against Lagged rent expense and headline CPI.
REQ-Q27-11-02: enforce At first filing dissemination; next-quarter forecasts exclude later lease revisions and CPI releases.
REQ-Q27-11-03: reproduce Fixed rent with no CPI clause must not be labeled floating; unknown cap returns interval.
NFR-Q27-11-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-11-01: 10% lower next-year rent cash-flow MAE at >=60% issuer coverage; 98% clause extraction precision.
AC-Q27-11-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: EDGAR filings available; clause granularity and issuer coverage uncertain, XBRL alone insufficient. Licensed: Issuer estimates and historical equity/credit prices. Permissioned: Optional approved portfolio exposure for shadow decisions.
Risks: Lease disclosure survivorship, renewal selection, double-counting variable rent.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 115; annual benefit 125 net of incremental execution frictions, launch delay 4 months; driver $250m monitored exposure x 5 bp annual decision value. Undiscounted ROI = (B*(24-d)/12-C)/C = +81.2%; at 50% benefit -9.4%; zero benefit -100%; break-even annual benefit 69.0k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
