# 14 — US Duty Drawback Lag and Net Tariff Exposure

**B — Domestic/global quant | US import/export industrial equities | Priority 94/100 | Proposal only**

## Architecture
Raw source adapter → immutable revision ledger → domain feature/constraint builder → Gross import duty proxy → Partial-identification net cash burden model → Hierarchical refund timing model with evidence spans challenger → independent evaluator. Domain fields: HTS code, tariff rate, import/export aggregates, issuer disclosure, eligible program, refund filing/payment evidence. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Domain join: Use tariff rules effective and published by decision, original trade releases and filing acceptance; later refunds labels.
Use polars, scipy, statsmodels behind typed interfaces; batch input keyed by stable domain IDs and decision timestamp, not latest snapshot. Exclude records with uncertain rights. Output decision_id, predicted_target/interval or action proposal, eligible capacity, reason, baseline delta, cost estimate and evidence refs.
Alternative: retain Gross import duty proxy if candidate fails; report negative evidence, do not add complexity to rescue holdout. Key risks: Ineligible tariff, duplicate claims, retroactive tariff revisions, export not qualifying. Review domain math with independent validator before collecting private records.
