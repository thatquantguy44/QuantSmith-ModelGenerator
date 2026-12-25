# 18 — US gas takeaway network binding capacity

Category: B — Domestic/global quant | Geography: US commodities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-18-01: construct EIA pipeline vintages, in-service dates, production, demand, regional prices, outage and firm capacity where licensed with immutable vintages.
REQ-18-02: implement min_f sum_e c_e f_e + sum_n p_n u_n; flow conservation A f+s+u=d, 0<=f_e<=K_e effective capacity, u>=0 unmet demand; dual node price gap proxy, not executable quote.
REQ-18-03: compare production and seasonal price history against min-cost network flow plus residual regression; advanced alternative stochastic congestion and outage scenarios only after baseline.
NFR-18-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-18-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-18-01: 10% lower basis MAE; mass balance and capacity constraints always pass.
AC-18-02: reject or correctly handle announced but not commissioned segment; outage; disconnected node. Risk: future project status, double-counted parallel segments, contractual capacity unknown.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
