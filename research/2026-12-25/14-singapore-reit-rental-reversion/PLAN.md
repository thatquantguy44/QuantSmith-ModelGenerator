# 14 — Singapore REIT lease-expiry rental reversion

Category: B — Domestic/global quant | Geography: Singapore real estate equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest SGX quarterly lease expiry schedules, rent reversion, occupancy, property type and NOI into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: after issuer announcement; next four quarters forecast. Define outcome label only after outcome availability; do not join it into features. Quarantine weighted-average lease expiry not actual schedule, hindsight rent, disposed properties.
Architecture: source adapter -> typed validation -> as-of materializer -> lagged NOI and current occupancy -> lease-cohort cash-flow bridge -> independent evaluator -> signed review. Alternative hierarchical competing-risk renewal and vacancy model; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
