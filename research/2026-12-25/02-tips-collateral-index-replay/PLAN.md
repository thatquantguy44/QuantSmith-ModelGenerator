# 02 — TIPS collateral index-ratio convention replay

Category: A — Securities finance | Geography: US Treasury collateral

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest CUSIP, ratio schedule/vintage, clean price, accrual convention, haircut, independent reference mark into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: before margin calculation; known future ratio only if already published. Define outcome label only after outcome availability; do not join it into features. Quarantine retroactive ratios, price already adjusted, maturity floor incorrectly applied before redemption.
Architecture: source adapter -> typed validation -> as-of materializer -> nominal face value mark -> typed decimal TIPS valuation adapter -> independent evaluator -> signed review. Alternative independent dual calculation with interval marks; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
