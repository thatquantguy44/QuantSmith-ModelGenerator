# 19 — Norway petroleum fiscal FX conversion and NOK hedging

Category: B — Domestic/global quant | Geography: Norway FX/global macro

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-19-01: construct Norges Bank monthly announcements and historical daily conversion schedule, FX quotes, oil and rates with immutable vintages.
REQ-19-02: implement r_NOK,t+h=alpha+beta (F_t-E_{t-1}F_t)/ADV_t+gamma X_t+e; F signed announced daily conversion, ADV matched market turnover or omit normalization, X oil, rates, broad USD; use actual quote times.
REQ-19-03: compare oil/rates/FX autoregression against announcement surprise regression; advanced alternative state-dependent local projections with placebo dates only after baseline.
NFR-19-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-19-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-19-01: 10% lower next-week hedge RMSE net spread; no attribution to intervention without identification.
AC-19-02: reject or correctly handle unchanged announcement; month-end holiday; negative amount. Risk: using next-month announcement early, sign inversion, inferred actual intraday order timing.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
