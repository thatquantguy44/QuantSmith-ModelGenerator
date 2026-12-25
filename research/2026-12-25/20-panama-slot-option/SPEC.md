# 20 — Panama Canal advance-slot option and freight exposure

Category: B — Domestic/global quant | Geography: Global shipping and commodities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-20-01: construct Canal program announcements, booking availability, vessel classes, water restrictions, historical voyage and freight quotes with immutable vintages.
REQ-20-02: implement min_a E[p_a + k T_a + fuel_a + penalty_a] subject a in eligible booking/wait/reroute choices; p reservation fee, k daily vessel cost, T elapsed days, fuel/penalty USD; respect draft and arrival windows.
REQ-20-03: compare always regular booking or wait against scenario discrete-choice cost model; advanced alternative stochastic queue model with capacity and option value only after baseline.
NFR-20-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-20-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-20-01: 10% lower simulated voyage cost at equal deadline performance; validate wait quantiles.
AC-20-02: reject or correctly handle unavailable slot, drought restriction, missed arrival window. Risk: hindsight auction award, selection of completed voyages, route eligibility.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
