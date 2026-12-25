# 11 — Corporate interest-rate swap-adjusted debt exposure

Category: B — Domestic/global quant | Geography: US equities and credit

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest debt and swap footnotes, benchmark, maturities, notional, cash interest expense, filing accession into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: after filing dissemination; next quarter forecast. Define outcome label only after outcome availability; do not join it into features. Quarantine notional mistaken for fair value, hedges expire, current restated filings.
Architecture: source adapter -> typed validation -> as-of materializer -> reported floating debt share -> evidence-backed reset-bucket bridge plus panel regression -> independent evaluator -> signed review. Alternative partial identification of missing swap schedules and scenario cash-flow model; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
