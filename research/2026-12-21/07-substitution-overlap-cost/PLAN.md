# 07 — Repo Substitution In-Flight Collateral Overlap Cost

**A — Securities finance | US DVP and bilateral repo | Priority 91/100 | Proposal only**

## Architecture
Raw source adapter → immutable revision ledger → domain feature/constraint builder → First-available replacement and immediate reservation → Event replay plus feasible start-time optimization → Scenario scheduling with tail completion times challenger → independent evaluator. Domain fields: substitution_id, original_lot, replacement_lot, reserve/settle/release times, coverage, transfer fee, cutoffs. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Domain join: Only confirmed release/settlement states and available cutoff rules; no assumed instant swap.
Use simpy, ortools, polars behind typed interfaces; batch input keyed by stable domain IDs and decision timestamp, not latest snapshot. Exclude records with uncertain rights. Output decision_id, predicted_target/interval or action proposal, eligible capacity, reason, baseline delta, cost estimate and evidence refs.
Alternative: retain First-available replacement and immediate reservation if candidate fails; report negative evidence, do not add complexity to rescue holdout. Key risks: Late original release, replacement fail, duplicate events, missing finality. Review domain math with independent validator before collecting private records.
