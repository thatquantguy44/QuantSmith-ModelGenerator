# 03 — Cash collateral reinvestment pool unitization dilution

Category: A — Securities finance | Geography: US securities lending

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest pool holdings, approved NAV marks, participant subscriptions/redemptions, cash accrual and fees into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: at authorized dealing cutoff, before allocating units; freeze NAV version. Define outcome label only after outcome availability; do not join it into features. Quarantine backdated subscriptions, corrected NAV, treating unavailable pool marks as known.
Architecture: source adapter -> typed validation -> as-of materializer -> allocate return by end-of-day cash balance -> decimal unit ledger with cash flow timing -> independent evaluator -> signed review. Alternative uncertainty bounds on stale NAV + event replay; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
