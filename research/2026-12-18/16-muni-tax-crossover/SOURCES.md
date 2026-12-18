# Source ladder — Municipal Tax-Equivalent Crossover Curve
**QMG-20261218-16 | B — Domestic/global quantitative research | US munis/Treasuries | draft design, not implemented**

## Public first (pages retrieved December 18, 2026)
- [MSRB EMMA](https://emma.msrb.org/EmmaHelp/DiscoveringTradePrices) — Public trade prices and yields; executable quotes/bulk history separate.
- [Treasury MSPD](https://fiscaldata.treasury.gov/datasets/monthly-statement-public-debt/) — CUSIP maturity and coupon schedule; November vintage updated December 4.
- Synthetic fixtures from the schema in SPEC; source portals are not evidence of access to exact historical series.

## Licensed
historical executable quotes and reference data. Confirm rights, historical snapshots, coverage, price, and redistribution terms before access.

## Permissioned
approved mandate tax scenarios only. Only approved private environment; do not commit.

## Evidence gates
CUSIP,trade time,yield convention,call schedule,tax status,curve,bid/ask; known terms and quotes only; no future corrections. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.
No standalone academic paper independently verified in this edition; related official methodology is context, not empirical validation. tax rates heterogeneous; public trades not executable quotes
