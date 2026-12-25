# 15 — Vietnam domestic value-added export exposure

Category: B — Domestic/global quant | Geography: Vietnam/Asian macro and equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

REQ-15-01: construct OECD TiVA vintages, Vietnam sector exports and production, FX and issuer geography with immutable vintages.
REQ-15-02: implement DVA_t=sum_s e_st theta_s,v; e sector gross exports, theta latest then-known domestic value-added share in [0,1]; scenario intervals for stale theta; no firm-level inference from country shares.
REQ-15-03: compare gross export growth against fixed-vintage value-added weighted export panel; advanced alternative state-space bounds for changing input mix only after baseline.
NFR-15-01: Use observed_at, published_at, ingested_at, available_at=max(published_at, authorized receipt/ingestion time), source_id, version, units and rights. Reject unknown availability rather than impute from observation dates. Freeze immutable input hashes, split chronologically before fitting, purge overlapping labels and keep terminated entities; never use revised data as if first published.
NFR-15-02: deterministic seeded replay, read-only outputs, no legal inference or action authorization; report runtime p95 on documented hardware, target under 5 minutes per batch prototype, not measured.
AC-15-01: 10% lower industrial value-added growth MAE; sensitivity to stale weights.
AC-15-02: reject or correctly handle gross exports rise with lower domestic share; missing sector mapping. Risk: using newest TiVA historically, sector mapping changes, reexports misclassified.
Hypothesis: candidate satisfies AC-01; null otherwise. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
