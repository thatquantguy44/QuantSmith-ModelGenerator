# 17 — Korean won 24-hour session price discovery

Category: B — Domestic/global quant | Geography: Korea FX

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest BOK reform notices, synchronized spot/NDF quotes and fees, calendar, macro releases into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: timestamp by receipt, decide at pre-specified overlapping windows; regime dates frozen. Define outcome label only after outcome availability; do not join it into features. Quarantine asynchronous stale quotes, future session returns, simultaneous reforms.
Architecture: source adapter -> typed validation -> as-of materializer -> fixed local-session hedge timing -> session-specific error-correction model -> independent evaluator -> signed review. Alternative regime-switching price discovery with matched control currencies; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
