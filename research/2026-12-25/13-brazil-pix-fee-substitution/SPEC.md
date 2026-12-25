# 13 — Brazil Pix payment substitution and bank fee income

Category: B — Domestic/global quant | Geography: Brazil financial equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-13-01: construct BCB Pix transactions, traditional payment volume, bank fee segment filings, bank customer counts with immutable vintages.
REQ-13-02: implement fee_it=alpha_i+beta exposure_i0*PixShare_t+gamma X_it+e; exposure fixed pre-period, PixShare comparable transaction share, X rate, activity and bank mix; fees normalized by active customers where disclosed.
REQ-13-03: compare lagged fee growth and economic activity against fixed-effects exposure panel; advanced alternative staggered adoption/shift-share design with pretrends only after baseline.
NFR-13-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-13-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-13-01: 10% lower fee-income MAE; causal language only with credible exogeneity and placebo tests.
AC-13-02: reject or correctly handle Pix increases while total payments grow; unknown bank exposure. Risk: national totals assigned to firms, missing baseline payment categories, survivorship.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
