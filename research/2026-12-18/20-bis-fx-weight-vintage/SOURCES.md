# Source ladder — BIS Effective FX Weight Vintage Import-Cost Exposure
**QMG-20261218-20 | B — Domestic/global quantitative research | Multi-country including EM | draft design, not implemented**

## Public first (pages retrieved December 18, 2026)
- [BIS effective rates](https://data.bis.org/topics/EER?m=6%257) — Trade-weighted nominal and real FX rates; weights vary over time.
- [BIS release calendar](https://data.bis.org/release-calendar?m=2642) — December 17 release lists November monthly and December 14 daily effective FX data.
- Synthetic fixtures from the schema in SPEC; source portals are not evidence of access to exact historical series.

## Licensed
archived import weights/FX and tradable quotes. Confirm rights, historical snapshots, coverage, price, and redistribution terms before access.

## Permissioned
optional cross-country risk budgets. Only approved private environment; do not commit.

## Evidence gates
country,partner,weight vintage/release,FX,producer price release; prohibit weights based on future trade years; country holdout. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.
No standalone academic paper independently verified in this edition; related official methodology is context, not empirical validation. BIS weights reflect competition not importer-specific exposure; archived weights may be missing
