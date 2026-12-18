---
name: sbc-buyback-net-dilution
description: "Stock Compensation Net Dilution versus Buyback Offset research workflow for US equities"
---
# Reusable research skill
**QMG-20261218-11 | B — Domestic/global quantitative research | US equities | draft design, not implemented**

Trigger: Distinguish genuine net share shrinkage from employee issuance.

1. Read SPEC and source rights; reconstruct issuer,accession,period,end shares,repurchased shares,award settlement,split factor; accepted filing before next-session decision, preserve restatements at decision time.
2. Build synthetic positive and negative fixtures, including MAE, residual, evidence precision 98%; split and treasury retirement.
3. Run/verify baseline buyback yield and lagged share growth before candidate accession-aware share bridge + panel regression; compare advanced interval issuance residual and delisted-issuer panel only if warranted.
4. Freeze splits and costs, test hypothesis: Improve next-year share growth MAE 10% over buyback yield and lagged growth.
5. Stress SBC expense not shares; weighted-average versus endpoint distinction; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
