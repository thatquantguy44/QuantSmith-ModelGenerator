# 08 — Locate Request Expiry Censoring and Latent Demand Lifetime

**A — Securities finance | US stock loan | Priority 90/100 | Proposal only**

## Architecture
Raw source adapter → immutable revision ledger → domain feature/constraint builder → Treat expiry as cancellation → Competing-risk survival with censored requests → Joint informative censoring model with partial identification challenger → independent evaluator. Domain fields: request_id, open_at, explicit_cancel_at, fill_at, administrative_expiry_at, followup_label, requested_qty. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Domain join: Feature cutoff at request arrival or decision; subsequent reopen and cancellation are labels, not predictors.
Use lifelines, scipy, scikit-learn behind typed interfaces; batch input keyed by stable domain IDs and decision timestamp, not latest snapshot. Exclude records with uncertain rights. Output decision_id, predicted_target/interval or action proposal, eligible capacity, reason, baseline delta, cost estimate and evidence refs.
Alternative: retain Treat expiry as cancellation if candidate fails; report negative evidence, do not add complexity to rescue holdout. Key risks: Expiry followed by fill, duplicate request, informative expiry. Review domain math with independent validator before collecting private records.
