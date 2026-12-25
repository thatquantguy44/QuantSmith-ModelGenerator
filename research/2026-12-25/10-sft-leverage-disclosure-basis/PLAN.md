# 10 — SFT leverage disclosure measurement-basis normalization

Category: A — Securities finance | Geography: Global bank balance sheets

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest Pillar 3 LR2, accounting reconciliation, reporting basis and public release timestamps into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: quarterly after actual publication; no backfill of changed basis. Define outcome label only after outcome availability; do not join it into features. Quarantine mixing jurisdictions, retroactive reporting bases, missing banks.
Architecture: source adapter -> typed validation -> as-of materializer -> rank raw disclosed SFT exposure ratios -> evidence-backed basis classification and matched panel -> independent evaluator -> signed review. Alternative partially identified comparable rankings; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
