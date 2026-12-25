# 15 — Vietnam domestic value-added export exposure

Category: B — Domestic/global quant | Geography: Vietnam/Asian macro and equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest OECD TiVA vintages, Vietnam sector exports and production, FX and issuer geography into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: after monthly exports with latest published TiVA only; quarterly output forecast. Define outcome label only after outcome availability; do not join it into features. Quarantine using newest TiVA historically, sector mapping changes, reexports misclassified.
Architecture: source adapter -> typed validation -> as-of materializer -> gross export growth -> fixed-vintage value-added weighted export panel -> independent evaluator -> signed review. Alternative state-space bounds for changing input mix; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
