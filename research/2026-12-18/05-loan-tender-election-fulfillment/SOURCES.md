# Source ladder — Voluntary Tender Election Fulfillment on Open Loans
**QMG-20261218-05 | A — Securities finance | US/EU equity lending | draft design, not implemented**

## Public first (pages retrieved December 18, 2026)
- [DTCC reorganizations](https://www.dtcc.com/products-and-services/asset-services/corporate-actions-processing/reorganizations) — Election workflow reference, not open historical election records.
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.
- Synthetic fixtures from the schema in SPEC; source portals are not evidence of access to exact historical series.

## Licensed
historical offer terms and corporate actions. Confirm rights, historical snapshots, coverage, price, and redistribution terms before access.

## Permissioned
authorized elections and loan events. Only approved private environment; do not commit.

## Evidence gates
election,loan,owner authorization,option,cutoff,return ack,settlement; proration only when released; decisions before approved deadline. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.
No standalone academic paper independently verified in this edition; related official methodology is context, not empirical validation. tender eligibility and acceptance distinct; no overrides
