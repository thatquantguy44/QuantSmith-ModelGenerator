# 01 — Cleared repo adoption versus genuine migration

Category: A — Securities finance | Geography: US Treasury repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-01-01: construct ISDA-Actrix monthly cleared ADV; harmonized OFR total and uncleared turnover, venue coverage and counting basis with immutable vintages.
REQ-01-02: implement M in [max(0,C1-C0-G), min(C1,U0)] under no cleared exits, where C is comparable cleared turnover, U0 initial uncleared turnover, G upper bound on new cleared flow; relax no-exit assumption in sensitivity.
REQ-01-03: compare trailing cleared share against interval accounting + constrained panel; advanced alternative optimal transport bounds with entry/exit scenarios only after baseline.
NFR-01-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-01-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-01-01: 10% lower next-month share MAE; 90% synthetic migration-bound coverage; do not identify participants.
AC-01-02: reject or correctly handle No migration with identical observed turnover increase; incompatible gross/net definitions. Risk: double-counted matched legs; inconsistent ADV denominators; unknown entry.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
