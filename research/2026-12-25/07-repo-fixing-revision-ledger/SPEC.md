# 07 — Repo benchmark same-day revision reconciliation

Category: A — Securities finance | Geography: US floating repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-07-01: construct initial/revised benchmark timestamps, contract fixing policy, principal and accrual days with immutable vintages.
REQ-07-02: implement Delta A=sum_d N_d alpha_d (r_final,d-r_used,d) 1{contract permits revision}; N principal, alpha year fraction, r versioned rate; final selection follows contract and timestamp, not always latest.
REQ-07-03: compare overwrite fixing with latest observation against bitemporal decimal rate revision ledger; advanced alternative versioned policy automaton with independent replay only after baseline.
NFR-07-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-07-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-07-01: 100% seeded prohibited revisions detected; 20% lower verified adjustment costs.
AC-07-02: reject or correctly handle revision after cutoff; contract first-fixing-only; duplicate revision event. Risk: final-vintage overwrite, missing original snapshots, revisions after invoice lock.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
