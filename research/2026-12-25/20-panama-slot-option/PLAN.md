# 20 — Panama Canal advance-slot option and freight exposure

Category: B — Domestic/global quant | Geography: Global shipping and commodities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest Canal program announcements, booking availability, vessel classes, water restrictions, historical voyage and freight quotes into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: at booking decision; only published slot availability, not future realized waits. Define outcome label only after outcome availability; do not join it into features. Quarantine hindsight auction award, selection of completed voyages, route eligibility.
Architecture: source adapter -> typed validation -> as-of materializer -> always regular booking or wait -> scenario discrete-choice cost model -> independent evaluator -> signed review. Alternative stochastic queue model with capacity and option value; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
