# 12 — UK RPI reform liability hedge basis

Category: B — Domestic/global quant | Geography: UK rates and inflation derivatives

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-12-01: construct DMO index-linked cash flows, ONS RPI/CPIH releases, liability index definition, reform announcement history, hedge quotes with immutable vintages.
REQ-12-02: implement min_w sum_s p_s(L_s-H_s w)^2+sum c_j|w_j|; L liability cash flow under clause-specific inflation paths, H gilt/swap payoff matrix, w positions; duration, collateral and approved gross limits.
REQ-12-03: compare single RPI duration hedge against scenario cash-flow matched quadratic optimizer; advanced alternative robust reform-basis and inflation regime optimization only after baseline.
NFR-12-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-12-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-12-01: 10% lower scenario hedge RMSE at same cost and liquidity; stress across reform basis paths.
AC-12-02: reject or correctly handle 8-month vs 3-month lag; CPI-linked liability; reform scenario shift. Risk: known future realized RPI, mixing lag conventions, liability caps/floors omitted.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
