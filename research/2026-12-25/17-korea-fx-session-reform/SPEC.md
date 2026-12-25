# 17 — Korean won 24-hour session price discovery

Category: B — Domestic/global quant | Geography: Korea FX

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-17-01: construct BOK reform notices, synchronized spot/NDF quotes and fees, calendar, macro releases with immutable vintages.
REQ-17-02: implement delta p_on,t=alpha(p_off,t-1-p_on,t-1-basis_t)+sum beta_k delta p_t-k+e; p synchronized log spot-equivalent quotes, basis adjusts NDF maturity/carry; only executable overlapping sessions; no cross-venue parity assumption.
REQ-17-03: compare fixed local-session hedge timing against session-specific error-correction model; advanced alternative regime-switching price discovery with matched control currencies only after baseline.
NFR-17-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-17-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-17-01: 10% lower out-of-sample hedge slippage RMSE at comparable fill and size; placebo reform dates.
AC-17-02: reject or correctly handle holiday session, zero depth, noncomparable NDF maturity. Risk: asynchronous stale quotes, future session returns, simultaneous reforms.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
