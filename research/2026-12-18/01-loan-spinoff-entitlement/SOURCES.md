# Source ladder — Spin-Off Loan Multi-Asset Entitlement Ledger
**QMG-20261218-01 | A — Securities finance | US equities | draft design, not implemented**

## Public first (pages retrieved December 18, 2026)
- [DTCC distributions](https://www.dtcc.com/products-and-services/asset-services/corporate-actions-processing/distributions) — Spin-offs and other distributions; not open participant records.
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.
- Synthetic fixtures from the schema in SPEC; source portals are not evidence of access to exact historical series.

## Licensed
corporate-action and identifier history. Confirm rights, historical snapshots, coverage, price, and redistribution terms before access.

## Permissioned
approved agreement and delivery records. Only approved private environment; do not commit.

## Evidence gates
loan_id,event_id,asset,record date,ratio,settlement IDs; use accepted announcement versions known by decision, never final fractional price before release. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.
No standalone academic paper independently verified in this edition; related official methodology is context, not empirical validation. custodian distribution need not equal contractual borrower obligation
