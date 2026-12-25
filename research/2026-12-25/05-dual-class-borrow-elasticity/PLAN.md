# 05 — Dual-class equity relative borrow scarcity

Category: A — Securities finance | Geography: US equity lending

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest historical share classes, rights, prices, lending fees and short interest vintages into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: after recorded fee/price availability before next session. Define outcome label only after outcome availability; do not join it into features. Quarantine merger class conversion, current-only share class universe, short interest as borrow volume.
Architecture: source adapter -> typed validation -> as-of materializer -> lagged rights-adjusted price gap and liquidity -> paired fixed-effects regression -> independent evaluator -> signed review. Alternative hierarchical panel with class-specific supply shocks; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
