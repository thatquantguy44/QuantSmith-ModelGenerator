# 04 — Repo end-date alignment netting value

Category: A — Securities finance | Geography: US cleared Treasury repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-04-01: construct eligible quotes, signed settlement legs, clearing acceptance, maturity alternatives, cash needs and movement fees with immutable vintages.
REQ-04-02: implement min_x sum_j c_j x_j + k sum_d |b_d+sum_j a_dj x_j|; x_j binary quote selection, sum x=1, a signed par by settlement date and security, b existing eligible net obligations, k movement cost; enforce cash ladder, legal netting sets and approved tenor.
REQ-04-03: compare lowest all-in quote without movement cost against mixed-integer date-specific netting objective; advanced alternative scenario MILP with uncertain future obligations only after baseline.
NFR-04-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-04-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-04-01: 5% lower modeled all-in costs with zero hard violations; match independent CCP obligation replay.
AC-04-02: reject or correctly handle opposite legs on different dates cannot net; no feasible alternative. Risk: future trades, assumed clearing acceptance, mismatched CUSIPs.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
