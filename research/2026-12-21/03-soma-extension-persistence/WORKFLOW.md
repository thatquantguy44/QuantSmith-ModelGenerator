# 03 — SOMA Loan Extension Persistence and Scarcity Duration

**A — Securities finance | US Treasury securities lending | Priority 95/100 | Proposal only**

1. Source: - [Public foundation](https://www.newyorkfed.org/markets/desk-operations/securities-lending) — Operations results include auctions, small-value exercises and extensions; not proof of dealer-level inventory.
   - [Public foundation](https://markets.newyorkfed.org/static/docs/markets-api.html) — API documents securities lending and extensions separately.
   - [Public foundation](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Preliminary 3pm ET; cleared usually one-day lag, triparty two; confidentiality suppression.
2. Freeze decision snapshot: Only after operation results disseminate; exclude exercises and use licensed quotes timestamped before prediction; later labels withheld. Validate CUSIP, operation_type, accepted_par, extension_par, extension_fee, released_at, GC/specific repo rate.
3. Register H1 Extension-aware features reduce next-five-business-day issue scarcity forecast pinball loss by 10% over auction-only signals. before holdout.
4. Baseline Lagged specialness and ordinary auction demand; then Panel quantile regression with extension share; challenger Hierarchical duration-state model with interval-censored episodes only on development set.
5. Evaluate Pinball loss at 0.9, calibration, stable issue holdout, run Exercise mixed into extensions, zero amounts, missing quotes not zero, compare same rights/feasibility and costs.
6. Report confidence intervals, failures, Illustrative only: 24-month all-in research/engineering/data/maintenance cost $105k; launch month 5; annual net operating benefit $90k, assumption $450m hypothetical monitored financing × 2 bp net annual decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +35.7%; 50% realization -32.1%; zero benefit −100%; break-even annual benefit $66.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
7. Reviewer approves further research or archives negative result. No automatic execution. BLOCKED for empirical validation: CUSIP specific repo quotes; Approved desk scarcity alerts and economic capacity. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.
