# 04 — Shared Settlement-Agent Concentration Stress

**A — Securities finance | US cleared and bilateral repo | Priority 94/100 | Proposal only**

## Architecture
Raw source adapter → immutable revision ledger → domain feature/constraint builder → Counterparty notional HHI → Bipartite confirmed-dependency stress → Robust flow under correlated capacity outages challenger → independent evaluator. Domain fields: obligation_id, confirmed_agent_id, route_share, notional, capacity, service_status, delay_label. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Domain join: Agent mappings must be known and authorized before stress date; incident outcomes are labels.
Use networkx, scipy, cvxpy behind typed interfaces; batch input keyed by stable domain IDs and decision timestamp, not latest snapshot. Exclude records with uncertain rights. Output decision_id, predicted_target/interval or action proposal, eligible capacity, reason, baseline delta, cost estimate and evidence refs.
Alternative: retain Counterparty notional HHI if candidate fails; report negative evidence, do not add complexity to rescue holdout. Key risks: Missing agent mapping, double-counted routes, capacity breach. Review domain math with independent validator before collecting private records.
