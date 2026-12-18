# Source ladder — Index Dividend Futures Declaration-to-Settlement Bridge
**QMG-20261218-17 | B — Domestic/global quantitative research | US index derivatives | draft design, not implemented**

## Public first (pages retrieved December 18, 2026)
- [CME dividend futures primer](https://www.cmegroup.com/articles/2024/equity-index-dividend-futures-a-primer.html) — Dividend-point contract reference; licensed historical quotes separate.
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.
- Synthetic fixtures from the schema in SPEC; source portals are not evidence of access to exact historical series.

## Licensed
licensed index constituents/divisors and futures quotes. Confirm rights, historical snapshots, coverage, price, and redistribution terms before access.

## Permissioned
approved dividend exposure and limits. Only approved private environment; do not commit.

## Evidence gates
index members,divisor,declaration/ex-date,ordinary flag,contract calendar,quote; freeze announcement and membership as-of. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.
No standalone academic paper independently verified in this edition; related official methodology is context, not empirical validation. membership and executable history licensing; declared dividends can change
