# 19 — Treasury Auction Bidder-Allotment Surprise and Curve Hedge

**B — Domestic/global quant | US rates | Priority 89/100 | Proposal only**

## Architecture
Raw source adapter → immutable revision ledger → domain feature/constraint builder → Tail, bid-to-cover and lagged curve → Composition residual ridge/local projection → Compositional log-ratio hierarchical panel with regime changes challenger → independent evaluator. Domain fields: auction_id, tenor, offering, competitive category accepted amounts, result time, when-issued price, curve quotes. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Domain join: At official result dissemination; when-issued reference quote strictly pre-result; execute only next feasible quote.
Use statsmodels, scipy, polars behind typed interfaces; batch input keyed by stable domain IDs and decision timestamp, not latest snapshot. Exclude records with uncertain rights. Output decision_id, predicted_target/interval or action proposal, eligible capacity, reason, baseline delta, cost estimate and evidence refs.
Alternative: retain Tail, bid-to-cover and lagged curve if candidate fails; report negative evidence, do not add complexity to rescue holdout. Key risks: Noncompetitive included in denominator, classification changes, result timestamp leak. Review domain math with independent validator before collecting private records.
