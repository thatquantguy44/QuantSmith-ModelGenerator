# 05 — Securities-Lending Benchmark Self-Inclusion Bias

**A — Securities finance | US/EU equity lending | Priority 93/100 | Proposal only**

## Architecture
Raw source adapter → immutable revision ledger → domain feature/constraint builder → Published aggregate benchmark → Leave-one-out matched peer estimator → Partial-identification hierarchical benchmark with contributor uncertainty challenger → independent evaluator. Domain fields: security_id, date, fee, weight, approved peer cohort, coverage, own contribution, fee convention. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Domain join: Peer snapshots as originally disseminated, not revised constituents; exclude evaluated participant only when permitted.
Use numpy, polars, statsmodels behind typed interfaces; batch input keyed by stable domain IDs and decision timestamp, not latest snapshot. Exclude records with uncertain rights. Output decision_id, predicted_target/interval or action proposal, eligible capacity, reason, baseline delta, cost estimate and evidence refs.
Alternative: retain Published aggregate benchmark if candidate fails; report negative evidence, do not add complexity to rescue holdout. Key risks: Single contributor, unknown weights, cash rebate sign mismatch. Review domain math with independent validator before collecting private records.
