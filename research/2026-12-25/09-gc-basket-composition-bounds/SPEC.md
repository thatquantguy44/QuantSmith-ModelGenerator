# 09 — General-collateral basket latent composition bounds

Category: A — Securities finance | Geography: European sovereign GC repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-09-01: construct versioned basket eligibility, public sovereign terms, yields, verified concentration caps, aggregate basket volume with immutable vintages.
REQ-09-02: implement min/max sum_i w_i d_i subject w_i>=0, sum w=1, w_i<=cap_i if verified, i in approved basket; d_i duration or stressed loss per unit; absent caps use broad simplex.
REQ-09-03: compare equal-weight basket duration against linear-program exposure bounds; advanced alternative distributionally robust moment-constrained bounds only after baseline.
NFR-09-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-09-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-09-01: 90%+ interval coverage on labeled holdout and 10% better interval score than broad simplex; abstain if no coverage evidence.
AC-09-02: reject or correctly handle all collateral on one eligible bond; no caps; missing basket rule. Risk: assuming rates identify allocations, current eligibility applied retrospectively.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
