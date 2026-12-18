# Source ladder — US Continuing-Lease Shelter Inflation Cohort Filter
**QMG-20261218-18 | B — Domestic/global quantitative research | US inflation and rates | draft design, not implemented**

## Public first (pages retrieved December 18, 2026)
- [BLS shelter methodology](https://www.bls.gov/cpi/factsheets/owners-equivalent-rent-and-rent.htm) — Rent sampling every six months; includes continuing renters.
- Synthetic fixtures from the schema in SPEC; source portals are not evidence of access to exact historical series.

## Licensed
licensed rental vintages and market curves. Confirm rights, historical snapshots, coverage, price, and redistribution terms before access.

## Permissioned
optional rates exposures. Only approved private environment; do not commit.

## Evidence gates
reference month,first release,CPI rent/OER,proxy vintage; monthly decisions after release; freeze lag weights before holdout. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.
No standalone academic paper independently verified in this edition; related official methodology is context, not empirical validation. new renters not continuing renters; seasonal adjustment revisions
