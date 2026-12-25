# 09 — General-collateral basket latent composition bounds

Category: A — Securities finance | Geography: European sovereign GC repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest versioned basket eligibility, public sovereign terms, yields, verified concentration caps, aggregate basket volume into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: at basket quote or stress review; use effective published basket rules. Define outcome label only after outcome availability; do not join it into features. Quarantine assuming rates identify allocations, current eligibility applied retrospectively.
Architecture: source adapter -> typed validation -> as-of materializer -> equal-weight basket duration -> linear-program exposure bounds -> independent evaluator -> signed review. Alternative distributionally robust moment-constrained bounds; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
