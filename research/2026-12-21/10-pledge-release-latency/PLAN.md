# 10 — Post-Maturity Pledge Release Latency and Reuse Readiness

**A — Securities finance | US collateral financing | Priority 88/100 | Proposal only**

## Architecture
Raw source adapter → immutable revision ledger → domain feature/constraint builder → Assume maturity releases collateral → Survival model plus hard availability state machine → Semi-Markov release process with constrained preplanning challenger → independent evaluator. Domain fields: lot_id, obligation_id, maturity_at, withdrawal_request_at, confirmation_at, restriction_status, balance. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Domain join: Decision at maturity/request; only final confirmations unlock inventory; late amendments update state prospectively.
Use lifelines, simpy, hypothesis behind typed interfaces; batch input keyed by stable domain IDs and decision timestamp, not latest snapshot. Exclude records with uncertain rights. Output decision_id, predicted_target/interval or action proposal, eligible capacity, reason, baseline delta, cost estimate and evidence refs.
Alternative: retain Assume maturity releases collateral if candidate fails; report negative evidence, do not add complexity to rescue holdout. Key risks: Maturity without release, rejected withdrawal, collateral reuse rights unclear. Review domain math with independent validator before collecting private records.
