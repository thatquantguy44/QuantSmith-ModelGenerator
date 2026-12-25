# 01 — Cleared repo adoption versus genuine migration

Category: A — Securities finance | Geography: US Treasury repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Adapter: ingest ISDA-Actrix monthly cleared ADV; harmonized OFR total and uncleared turnover, venue coverage and counting basis into immutable partitioned Parquet. Key = source-specific entity/instrument/event + observed_at + version; assert uniqueness. Include currency/quantity units, evidence URL and hash. Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
Decision clock: monthly after actual report publication; predict next-month cleared share. Define outcome label only after outcome availability; do not join it into features. Quarantine double-counted matched legs; inconsistent ADV denominators; unknown entry.
Architecture: source adapter -> typed validation -> as-of materializer -> trailing cleared share -> interval accounting + constrained panel -> independent evaluator -> signed review. Alternative optimal transport bounds with entry/exit scenarios; use only if baseline and simpler candidate fail to explain residuals on development splits. Output decision_id, score or interval, baseline, constraint flags, abstain_reason, manifest_hash. No production writeback.
