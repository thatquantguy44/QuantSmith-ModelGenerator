# 08 — Beneficial-owner lending allocation disparity audit

Category: A — Securities finance | Geography: US/global agency lending

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-08-01: construct eligible owner inventory snapshot, request quantities, approved allocation policy, execution and fee outcomes with immutable vintages.
REQ-08-02: implement min_x sum_i |x_i/T_i - a_i| subject sum x=D, 0<=x_i<=available_i, mandate and indivisible lot constraints; T eligible opportunity size, a approved allocation target, D eligible demand; omit zero denominators.
REQ-08-03: compare approved FIFO or current documented rule against constrained allocation disparity audit; advanced alternative counterfactual assignment with clustered uncertainty and fairness constraints only after baseline.
NFR-08-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-08-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-08-01: 20% lower unexplained allocation disparity without reducing net contribution >2%; zero mandate violations.
AC-08-02: reject or correctly handle owner ineligible despite supply; ties; odd lots. Risk: conditioning on winners only, owner-specific rights omitted, ex post eligibility.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
