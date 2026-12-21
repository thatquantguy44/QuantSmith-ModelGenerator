# 18 — American Option Dividend Assignment Liquidity Risk

**B — Domestic/global quant | US equity options | Priority 90/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory contract_id, style, strike, expiry, multiplier, spot, dividend announcement/version, executable quote, exercise/assignment outcome; obtain rights for Historical option surfaces and dividends. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Dividend only after announced; option quotes before cutoff; actual assignment delivered later used only as outcome. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement ITM and days-to-expiry threshold; independent reference check and same universe. T04: implement Dividend-adjusted tree plus calibrated hazard; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases European exercise style, special dividend adjustment, early exercise despite OTM, correlated assignment; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate Brier, cash-flow RMSE, ES breach, carry; Dividend-aware exercise hazard cuts unexpected assignment cash-flow RMSE by 10% at fixed hedge carry versus moneyness rule. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
