# 06 — Callable bond collateral early-redemption risk

Category: A — Securities finance | Geography: US/Asian corporate repo collateral

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest call schedules, notice timestamps, bond prices, eligible inventory, scenario issuer call probability into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: daily before collateral decision; confirmed calls only after notice. Define outcome label only after outcome availability; do not join it into features. Quarantine using actual call date early, survivor-only bond master, confusion of notice and redemption.
Architecture: source adapter -> typed validation -> as-of materializer -> final maturity only -> discrete-time call hazard plus scenario buffer -> independent evaluator -> signed review. Alternative robust survival-driven replacement optimization; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
