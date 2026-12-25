# 14 — Singapore REIT lease-expiry rental reversion

Category: B — Domestic/global quant | Geography: Singapore real estate equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-14-01: construct SGX quarterly lease expiry schedules, rent reversion, occupancy, property type and NOI with immutable vintages.
REQ-14-02: implement Delta NOI=sum_b A_b p_b (r_new,b-r_old,b)(1-d_b) - incentives - incremental expenses; A expiring area, p renewal/reletting probability, d downtime fraction, r annual rent per area; 0<=p,d<=1.
REQ-14-03: compare lagged NOI and current occupancy against lease-cohort cash-flow bridge; advanced alternative hierarchical competing-risk renewal and vacancy model only after baseline.
NFR-14-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-14-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-14-01: 10% lower next-year NOI MAE; >=98% evidence mapping precision.
AC-14-02: reject or correctly handle zero expiry despite higher spot rents; vacancy and incentives. Risk: weighted-average lease expiry not actual schedule, hindsight rent, disposed properties.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
