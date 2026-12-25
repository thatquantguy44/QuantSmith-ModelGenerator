# 08 — Beneficial-owner lending allocation disparity audit

Category: A — Securities finance | Geography: US/global agency lending

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest eligible owner inventory snapshot, request quantities, approved allocation policy, execution and fee outcomes into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: before award; replay eligibility and opportunity at decision. Define outcome label only after outcome availability; do not join it into features. Quarantine conditioning on winners only, owner-specific rights omitted, ex post eligibility.
Architecture: source adapter -> typed validation -> as-of materializer -> approved FIFO or current documented rule -> constrained allocation disparity audit -> independent evaluator -> signed review. Alternative counterfactual assignment with clustered uncertainty and fairness constraints; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
