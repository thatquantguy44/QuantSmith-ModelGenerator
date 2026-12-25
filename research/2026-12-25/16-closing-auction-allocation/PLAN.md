# 16 — US closing auction imbalance-aware execution allocation

Category: B — Domestic/global quant | Geography: US equities microstructure

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest timestamped imbalance messages, quotes, closing auction prints, fees, eligible order outcomes into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: only messages known before venue-specific submission cutoff; no final cross price as feature. Define outcome label only after outcome availability; do not join it into features. Quarantine future imbalance updates, assuming own order has no impact, selection of filled orders.
Architecture: source adapter -> typed validation -> as-of materializer -> fixed percentage auction allocation -> constrained quantile impact model -> independent evaluator -> signed review. Alternative offline policy evaluation with conservative fill bounds; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
