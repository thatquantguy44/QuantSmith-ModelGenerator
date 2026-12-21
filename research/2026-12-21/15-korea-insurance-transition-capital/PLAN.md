# 15 — Korea Insurer K-ICS Transitional-Capital Dependence

**B — Domestic/global quant | Korean insurance equities and credit | Priority 93/100 | Proposal only**

## Architecture
Raw source adapter → immutable revision ledger → domain feature/constraint builder → Headline reported solvency ratio → Bounded transition-adjusted logistic panel → Hierarchical stress survival with changing relief schedule challenger → independent evaluator. Domain fields: insurer_id, available_capital, required_capital, relief type and amount, disclosure date, capital action. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Domain join: Use Dec 10 release for Sep-end ratios only after publication; approved transition schedule frozen by vintage.
Use pandas, scipy, statsmodels behind typed interfaces; batch input keyed by stable domain IDs and decision timestamp, not latest snapshot. Exclude records with uncertain rights. Output decision_id, predicted_target/interval or action proposal, eligible capacity, reason, baseline delta, cost estimate and evidence refs.
Alternative: retain Headline reported solvency ratio if candidate fails; report negative evidence, do not add complexity to rescue holdout. Key risks: Mix before/after relief, denominator zero, retroactive phase-out knowledge. Review domain math with independent validator before collecting private records.
