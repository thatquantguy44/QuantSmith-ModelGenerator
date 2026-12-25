# 05 — Dual-class equity relative borrow scarcity

Category: A — Securities finance | Geography: US equity lending

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-05-01: construct historical share classes, rights, prices, lending fees and short interest vintages with immutable vintages.
REQ-05-02: implement g_it=log(P_A/P_B)-v_it; g_{t+5}=alpha+beta(f_A-f_B)_t+gamma X_t+e; v is predetermined rights/ratio adjustment, f annual fees, X liquidity and voting-event controls; no cross-class delivery unless authorized.
REQ-05-03: compare lagged rights-adjusted price gap and liquidity against paired fixed-effects regression; advanced alternative hierarchical panel with class-specific supply shocks only after baseline.
NFR-05-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-05-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-05-01: 10% lower five-day gap MAE; sign stability in issuer holdout; no causal claim without exogenous supply.
AC-05-02: reject or correctly handle nonfungible classes; issuer conversion announced after decision. Risk: merger class conversion, current-only share class universe, short interest as borrow volume.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
