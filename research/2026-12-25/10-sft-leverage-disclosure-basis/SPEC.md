# 10 — SFT leverage disclosure measurement-basis normalization

Category: A — Securities finance | Geography: Global bank balance sheets

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-10-01: construct Pillar 3 LR2, accounting reconciliation, reporting basis and public release timestamps with immutable vintages.
REQ-10-02: implement D_i=E_i/A_i where E SFT leverage exposure, A comparable total leverage exposure; compare changes only within identical reporting basis and scope, else use [L,U] if independently disclosed; never infer daily data from snapshots.
REQ-10-03: compare rank raw disclosed SFT exposure ratios against evidence-backed basis classification and matched panel; advanced alternative partially identified comparable rankings only after baseline.
NFR-10-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-10-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-10-01: 98% basis extraction precision; 20% fewer adjudicated false rank changes; no invented daily exposure.
AC-10-02: reject or correctly handle quarter-end switches to averaging; unchanged economics with changed convention. Risk: mixing jurisdictions, retroactive reporting bases, missing banks.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
