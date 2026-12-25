# 07 — Repo benchmark same-day revision reconciliation

Category: A — Securities finance | Geography: US floating repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest initial/revised benchmark timestamps, contract fixing policy, principal and accrual days into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: first publication then authorized revision window; replay as-of invoice cutoff. Define outcome label only after outcome availability; do not join it into features. Quarantine final-vintage overwrite, missing original snapshots, revisions after invoice lock.
Architecture: source adapter -> typed validation -> as-of materializer -> overwrite fixing with latest observation -> bitemporal decimal rate revision ledger -> independent evaluator -> signed review. Alternative versioned policy automaton with independent replay; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
