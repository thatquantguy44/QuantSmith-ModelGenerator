---
name: korea-fx-session-reform
description: Research Korean won 24-hour session price discovery with temporal evidence and independent evaluation.
---

# 17 — Korean won 24-hour session price discovery

Category: B — Domestic/global quant | Geography: Korea FX

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and BOK reform notices, synchronized spot/NDF quotes and fees, calendar, macro releases.
2. Set decision clock to timestamp by receipt, decide at pre-specified overlapping windows; regime dates frozen; run future-record and holiday session, zero depth, noncomparable NDF maturity negative fixtures.
3. Independently implement delta p_on,t=alpha(p_off,t-1-p_on,t-1-basis_t)+sum beta_k delta p_t-k+e; p synchronized log spot-equivalent quotes, basis adjusts NDF maturity/carry; only executable overlapping sessions; no cross-venue parity assumption.; preserve units and hard constraints.
4. Fit fixed local-session hedge timing, then session-specific error-correction model; compare regime-switching price discovery with matched control currencies only with a development-set justification.
5. Evaluate 10% lower out-of-sample hedge slippage RMSE at comparable fill and size; placebo reform dates; inspect asynchronous stale quotes, future session returns, simultaneous reforms; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
