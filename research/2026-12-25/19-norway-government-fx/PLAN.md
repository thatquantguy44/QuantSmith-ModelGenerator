# 19 — Norway petroleum fiscal FX conversion and NOK hedging

Category: B — Domestic/global quant | Geography: Norway FX/global macro

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest Norges Bank monthly announcements and historical daily conversion schedule, FX quotes, oil and rates into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: at 10:00 Oslo last business day announcement or later; next eligible execution window. Define outcome label only after outcome availability; do not join it into features. Quarantine using next-month announcement early, sign inversion, inferred actual intraday order timing.
Architecture: source adapter -> typed validation -> as-of materializer -> oil/rates/FX autoregression -> announcement surprise regression -> independent evaluator -> signed review. Alternative state-dependent local projections with placebo dates; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
