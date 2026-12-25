# 18 — US gas takeaway network binding capacity

Category: B — Domestic/global quant | Geography: US commodities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest EIA pipeline vintages, in-service dates, production, demand, regional prices, outage and firm capacity where licensed into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: daily/weekly after published operational status; forecast next-week Waha basis. Define outcome label only after outcome availability; do not join it into features. Quarantine future project status, double-counted parallel segments, contractual capacity unknown.
Architecture: source adapter -> typed validation -> as-of materializer -> production and seasonal price history -> min-cost network flow plus residual regression -> independent evaluator -> signed review. Alternative stochastic congestion and outage scenarios; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
