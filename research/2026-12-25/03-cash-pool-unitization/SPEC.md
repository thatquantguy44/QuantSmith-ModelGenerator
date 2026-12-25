# 03 — Cash collateral reinvestment pool unitization dilution

Category: A — Securities finance | Geography: US securities lending

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-03-01: construct pool holdings, approved NAV marks, participant subscriptions/redemptions, cash accrual and fees with immutable vintages.
REQ-03-02: implement U'=U+F/n; A'=A+F; n=A/U; F signed owner cash flow, A pool NAV assets net liabilities, U units; U'>0, approved valuation cutoff and no unauthorized transfers.
REQ-03-03: compare allocate return by end-of-day cash balance against decimal unit ledger with cash flow timing; advanced alternative uncertainty bounds on stale NAV + event replay only after baseline.
NFR-03-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-03-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-03-01: 100% seeded wealth transfers found; 20% lower reconciliation expense; zero unexplained units.
AC-03-02: reject or correctly handle same-day contribution at stale NAV; negative redemption exceeding units. Risk: backdated subscriptions, corrected NAV, treating unavailable pool marks as known.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
