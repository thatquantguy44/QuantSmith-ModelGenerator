# 06 — Cash-Collateral Reinvestment Downgrade Liquidation Policy

**A — Securities finance | US agency securities lending | Priority 92/100 | Proposal only**

## Architecture
Raw source adapter → immutable revision ledger → domain feature/constraint builder → Immediate sale on confirmed downgrade → Deadline-constrained liquidation schedule → Stochastic impact and liquidity optimization challenger → independent evaluator. Domain fields: holding_id, rating event, policy version, position, executable quotes, liquidity needs, approved deadline. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Domain join: Rating action and rule version must be known at decision; executable bid/offer at sale, not future realized price.
Use cvxpy, scipy, polars behind typed interfaces; batch input keyed by stable domain IDs and decision timestamp, not latest snapshot. Exclude records with uncertain rights. Output decision_id, predicted_target/interval or action proposal, eligible capacity, reason, baseline delta, cost estimate and evidence refs.
Alternative: retain Immediate sale on confirmed downgrade if candidate fails; report negative evidence, do not add complexity to rescue holdout. Key risks: Mandatory immediate sale, gap risk, no bids, unavailable exemption. Review domain math with independent validator before collecting private records.
