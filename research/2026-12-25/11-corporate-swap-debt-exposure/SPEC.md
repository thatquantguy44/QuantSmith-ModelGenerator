# 11 — Corporate interest-rate swap-adjusted debt exposure

Category: B — Domestic/global quant | Geography: US equities and credit

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-11-01: construct debt and swap footnotes, benchmark, maturities, notional, cash interest expense, filing accession with immutable vintages.
REQ-11-02: implement E_b=D_float,b+S_receive_fixed,b-S_pay_fixed,b; D and S are compatible benchmark reset notionals in bucket b; sign convention verified, no double count; scenario interest change=sum E_b delta r_b yearfraction.
REQ-11-03: compare reported floating debt share against evidence-backed reset-bucket bridge plus panel regression; advanced alternative partial identification of missing swap schedules and scenario cash-flow model only after baseline.
NFR-11-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-11-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-11-01: 10% lower next-quarter interest-expense MAE; >=98% evidence precision.
AC-11-02: reject or correctly handle receive-fixed vs pay-fixed sign reversal; missing benchmark; expired swap. Risk: notional mistaken for fair value, hedges expire, current restated filings.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
