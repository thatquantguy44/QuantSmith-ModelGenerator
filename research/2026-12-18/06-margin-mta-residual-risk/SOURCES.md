# Source ladder — Margin Minimum Transfer Amount Residual Risk
**QMG-20261218-06 | A — Securities finance | US/EU bilateral SFT | draft design, not implemented**

## Public first (pages retrieved December 18, 2026)
- [ICMA repo introduction](https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/1-what-is-a-repo/) — Temporary collateral use; not specific legal terms.
- [OFR repo data](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Aggregate data, preliminary 15:00 ET; cleared one-business-day and tri-party two-business-day lag generally.
- Synthetic fixtures from the schema in SPEC; source portals are not evidence of access to exact historical series.

## Licensed
marks and margin services. Confirm rights, historical snapshots, coverage, price, and redistribution terms before access.

## Permissioned
approved agreement/call events. Only approved private environment; do not commit.

## Evidence gates
agreement,threshold,MTA,rounding,marks,call and settlement timestamps; approved version only, pending call not settled. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.
No standalone academic paper independently verified in this edition; related official methodology is context, not empirical validation. contract rules differ; no discretionary delay of required calls
