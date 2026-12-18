# Source ladder — Floating Repo Reset Exposure Hedge
**QMG-20261218-03 | A — Securities finance | US dollar repo | draft design, not implemented**

## Public first (pages retrieved December 18, 2026)
- [NY Fed rate methodology](https://www.newyorkfed.org/markets/reference-rates/additional-information-about-reference-rates) — Rate methodology; not individual funding exposures.
- [OFR repo data](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Aggregate data, preliminary 15:00 ET; cleared one-business-day and tri-party two-business-day lag generally.
- Synthetic fixtures from the schema in SPEC; source portals are not evidence of access to exact historical series.

## Licensed
executable OIS/futures historical quotes. Confirm rights, historical snapshots, coverage, price, and redistribution terms before access.

## Permissioned
approved contracts and hedge budgets. Only approved private environment; do not commit.

## Evidence gates
reset date, index, lag, notional, day count, futures/OIS bid/ask; only pre-decision quotes and first available fixings. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.
No standalone academic paper independently verified in this edition; related official methodology is context, not empirical validation. benchmark not equivalent to book funding; hedge may worsen tail
