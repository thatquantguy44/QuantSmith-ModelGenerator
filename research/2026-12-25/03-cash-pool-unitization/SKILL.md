---
name: cash-pool-unitization
description: Research Cash collateral reinvestment pool unitization dilution with temporal evidence and independent evaluation.
---

# 03 — Cash collateral reinvestment pool unitization dilution

Category: A — Securities finance | Geography: US securities lending

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and pool holdings, approved NAV marks, participant subscriptions/redemptions, cash accrual and fees.
2. Set decision clock to at authorized dealing cutoff, before allocating units; freeze NAV version; run future-record and same-day contribution at stale NAV; negative redemption exceeding units negative fixtures.
3. Independently implement U'=U+F/n; A'=A+F; n=A/U; F signed owner cash flow, A pool NAV assets net liabilities, U units; U'>0, approved valuation cutoff and no unauthorized transfers.; preserve units and hard constraints.
4. Fit allocate return by end-of-day cash balance, then decimal unit ledger with cash flow timing; compare uncertainty bounds on stale NAV + event replay only with a development-set justification.
5. Evaluate 100% seeded wealth transfers found; 20% lower reconciliation expense; zero unexplained units; inspect backdated subscriptions, corrected NAV, treating unavailable pool marks as known; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
