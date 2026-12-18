# Source ladder — Stock Compensation Net Dilution versus Buyback Offset
**QMG-20261218-11 | B — Domestic/global quantitative research | US equities | draft design, not implemented**

## Public first (pages retrieved December 18, 2026)
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.
- Synthetic fixtures from the schema in SPEC; source portals are not evidence of access to exact historical series.

## Licensed
point-in-time shares, delisted returns, corporate actions. Confirm rights, historical snapshots, coverage, price, and redistribution terms before access.

## Permissioned
optional authorized portfolio exposure. Only approved private environment; do not commit.

## Evidence gates
issuer,accession,period,end shares,repurchased shares,award settlement,split factor; accepted filing before next-session decision, preserve restatements. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.
No standalone academic paper independently verified in this edition; related official methodology is context, not empirical validation. SBC expense not shares; weighted-average versus endpoint distinction
