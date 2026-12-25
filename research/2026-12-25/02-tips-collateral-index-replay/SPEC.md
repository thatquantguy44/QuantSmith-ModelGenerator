# 02 — TIPS collateral index-ratio convention replay

Category: A — Securities finance | Geography: US Treasury collateral

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-02-01: construct CUSIP, ratio schedule/vintage, clean price, accrual convention, haircut, independent reference mark with immutable vintages.
REQ-02-02: implement V=q I (P+AI)/100 × (1-h); q original par, I published index ratio, P and AI unadjusted price and accrual per 100, h approved haircut. Reject adjusted inputs or unsupported convention; sum V>=required coverage.
REQ-02-03: compare nominal face value mark against typed decimal TIPS valuation adapter; advanced alternative independent dual calculation with interval marks only after baseline.
NFR-02-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-02-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-02-01: 100% seeded ratio errors; 25% fewer adjudicated false alerts; cent reconciliation.
AC-02-02: reject or correctly handle I=1.25 and adjusted price input; deflation ratio below 1. Risk: retroactive ratios, price already adjusted, maturity floor incorrectly applied before redemption.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
