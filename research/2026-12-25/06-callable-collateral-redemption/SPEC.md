# 06 — Callable bond collateral early-redemption risk

Category: A — Securities finance | Geography: US/Asian corporate repo collateral

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-06-01: construct call schedules, notice timestamps, bond prices, eligible inventory, scenario issuer call probability with immutable vintages.
REQ-06-02: implement min_x sum_s p_s [k_s x_s + penalty max(0,R-V_s)] + carry(x); V_s surviving eligible collateral after scenario call, R coverage, x authorized replacement schedule; never count unconfirmed cash as collateral.
REQ-06-03: compare final maturity only against discrete-time call hazard plus scenario buffer; advanced alternative robust survival-driven replacement optimization only after baseline.
NFR-06-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-06-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-06-01: 10% lower simulated coverage-shortfall expected shortfall at equal carry; no seeded breaches.
AC-06-02: reject or correctly handle callable but not called; notice cancelled; ineligible cash. Risk: using actual call date early, survivor-only bond master, confusion of notice and redemption.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
