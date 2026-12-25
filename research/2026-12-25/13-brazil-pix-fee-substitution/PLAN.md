# 13 — Brazil Pix payment substitution and bank fee income

Category: B — Domestic/global quant | Geography: Brazil financial equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest BCB Pix transactions, traditional payment volume, bank fee segment filings, bank customer counts into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: monthly/quarterly after actual release, predict next-quarter comparable fee income. Define outcome label only after outcome availability; do not join it into features. Quarantine national totals assigned to firms, missing baseline payment categories, survivorship.
Architecture: source adapter -> typed validation -> as-of materializer -> lagged fee growth and economic activity -> fixed-effects exposure panel -> independent evaluator -> signed review. Alternative staggered adoption/shift-share design with pretrends; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
