# 16 — US closing auction imbalance-aware execution allocation

Category: B — Domestic/global quant | Geography: US equities microstructure

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-16-01: construct timestamped imbalance messages, quotes, closing auction prints, fees, eligible order outcomes with immutable vintages.
REQ-16-02: implement min_x E[C_pre(Q-x)+C_cross(x)+k unfilled] + lambda ES(loss); Q signed order size, x auction allocation same sign with |x|<=|Q|, participation and deadlines enforced; model impact and fill separately.
REQ-16-03: compare fixed percentage auction allocation against constrained quantile impact model; advanced alternative offline policy evaluation with conservative fill bounds only after baseline.
NFR-16-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-16-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-16-01: 5% lower all-in implementation shortfall; fill noninferiority within 2pp, no cutoff breaches.
AC-16-02: reject or correctly handle late message, halt, no auction fill. Risk: future imbalance updates, assuming own order has no impact, selection of filled orders.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
