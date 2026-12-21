# 02 — Collateral Concentration Denominator-Cliff Stress

**A — Securities finance | US/EU collateralized financing | Priority 96/100 | Proposal only**

## Architecture
Raw source adapter → immutable revision ledger → domain feature/constraint builder → Static percentage cap check → Scenario ratio stress and buffer optimizer → Distributionally robust fractional constraints with joint withdrawals challenger → independent evaluator. Domain fields: lot_id, issuer_id, valuation_basis, price, haircut, concentration_cap, scenario_id, withdrawal_status. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Domain join: Recompute after confirmed valuations or approved withdrawals; scenario shocks frozen before validation.
Use numpy, scipy, cvxpy, hypothesis behind typed interfaces; batch input keyed by stable domain IDs and decision timestamp, not latest snapshot. Exclude records with uncertain rights. Output decision_id, predicted_target/interval or action proposal, eligible capacity, reason, baseline delta, cost estimate and evidence refs.
Alternative: retain Static percentage cap check if candidate fails; report negative evidence, do not add complexity to rescue holdout. Key risks: Unrelated asset shock, zero denominator, haircut basis mismatch. Review domain math with independent validator before collecting private records.
