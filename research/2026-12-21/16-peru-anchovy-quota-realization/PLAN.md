# 16 — Peru Anchovy Quota Realization and Fishmeal Feed-Cost Risk

**B — Domestic/global quant | Peru fisheries / global aquaculture equities | Priority 92/100 | Proposal only**

## Architecture
Raw source adapter → immutable revision ledger → domain feature/constraint builder → Announced quota × historical average yield → Constrained cumulative catch state model → Stochastic seasonal closure and yield model challenger → independent evaluator. Domain fields: season, region, quota_version, closure notice time, catch tonnes, yield, fishmeal price, importer exposure. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Domain join: Use original quota/closure announcements and released catches; no subsequent closure or final catch in features.
Use scipy, statsmodels, polars behind typed interfaces; batch input keyed by stable domain IDs and decision timestamp, not latest snapshot. Exclude records with uncertain rights. Output decision_id, predicted_target/interval or action proposal, eligible capacity, reason, baseline delta, cost estimate and evidence refs.
Alternative: retain Announced quota × historical average yield if candidate fails; report negative evidence, do not add complexity to rescue holdout. Key risks: Quota change, juvenile closure, unit mismatch, missing catch not zero. Review domain math with independent validator before collecting private records.
