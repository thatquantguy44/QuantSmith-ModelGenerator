# Source ladder — US Bank CRE Repricing versus Maturity Wall
**QMG-20261218-19 | B — Domestic/global quantitative research | US regional bank credit | draft design, not implemented**

## Public first (pages retrieved December 18, 2026)
- [FDIC BankFind](https://banks.data.fdic.gov/bankfind-suite/financialreporting) — Quarterly bank financial data; detailed loan terms not established.
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.
- Synthetic fixtures from the schema in SPEC; source portals are not evidence of access to exact historical series.

## Licensed
bank spreads and loan histories. Confirm rights, historical snapshots, coverage, price, and redistribution terms before access.

## Permissioned
approved loan terms if needed. Only approved private environment; do not commit.

## Evidence gates
bank,quarter,release,CRE class,disclosed reset/maturity,delinquency,macro; accepted filing only; failed/merged banks retained. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.
No standalone academic paper independently verified in this edition; related official methodology is context, not empirical validation. aggregate Call Reports lack loan terms/NOI; do not infer exact maturity
