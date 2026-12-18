# Source ladder — German Unfilled Order Coverage and Industrial Revenue
**QMG-20261218-12 | B — Domestic/global quantitative research | Germany/EU industrial equities | draft design, not implemented**

## Public first (pages retrieved December 18, 2026)
- [Destatis manufacturing](https://www.destatis.de/EN/Themes/Economic-Sectors-Enterprises/Industry-Manufacturing/_node.html) — Unfilled orders and coverage; not firm-level cancellations.
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.
- Synthetic fixtures from the schema in SPEC; source portals are not evidence of access to exact historical series.

## Licensed
European historical issuer segments and prices. Confirm rights, historical snapshots, coverage, price, and redistribution terms before access.

## Permissioned
optional approved earnings scenarios. Only approved private environment; do not commit.

## Evidence gates
sector,month,release,backlog,turnover,orders,price adjustment,vintage; join release time to next session; prior issuer exposures. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.
No standalone academic paper independently verified in this edition; related official methodology is context, not empirical validation. indices not additive; residual is not observed cancellations
