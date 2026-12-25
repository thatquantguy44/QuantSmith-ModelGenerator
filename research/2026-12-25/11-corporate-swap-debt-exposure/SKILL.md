---
name: corporate-swap-debt-exposure
description: Research Corporate interest-rate swap-adjusted debt exposure with temporal evidence and independent evaluation.
---

# 11 — Corporate interest-rate swap-adjusted debt exposure

Category: B — Domestic/global quant | Geography: US equities and credit

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and debt and swap footnotes, benchmark, maturities, notional, cash interest expense, filing accession.
2. Set decision clock to after filing dissemination; next quarter forecast; run future-record and receive-fixed vs pay-fixed sign reversal; missing benchmark; expired swap negative fixtures.
3. Independently implement E_b=D_float,b+S_receive_fixed,b-S_pay_fixed,b; D and S are compatible benchmark reset notionals in bucket b; sign convention verified, no double count; scenario interest change=sum E_b delta r_b yearfraction.; preserve units and hard constraints.
4. Fit reported floating debt share, then evidence-backed reset-bucket bridge plus panel regression; compare partial identification of missing swap schedules and scenario cash-flow model only with a development-set justification.
5. Evaluate 10% lower next-quarter interest-expense MAE; >=98% evidence precision; inspect notional mistaken for fair value, hedges expire, current restated filings; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
