# 04 — Repo end-date alignment netting value

Category: A — Securities finance | Geography: US cleared Treasury repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest eligible quotes, signed settlement legs, clearing acceptance, maturity alternatives, cash needs and movement fees into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: at quote selection before execution; only accepted existing legs. Define outcome label only after outcome availability; do not join it into features. Quarantine future trades, assumed clearing acceptance, mismatched CUSIPs.
Architecture: source adapter -> typed validation -> as-of materializer -> lowest all-in quote without movement cost -> mixed-integer date-specific netting objective -> independent evaluator -> signed review. Alternative scenario MILP with uncertain future obligations; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
