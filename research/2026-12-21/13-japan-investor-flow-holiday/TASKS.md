# 13 — Japan Foreign Securities Flow Holiday and Sign Harmonization

**B — Domestic/global quant | Japan FX and global rates | Priority 95/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory report_date, period_start/end, transaction category, flow JPY, sign regime, holiday count, FX observations; obtain rights for Executable USDJPY/forward quotes. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Weekly release after official publication, Dec 17 report available; never use later revisions or full current-week prices. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Raw weekly net flow plus lagged RV; independent reference check and same universe. T04: implement Calendar-normalized robust regression; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Pre-2014 sign inversion, holiday shortened week, revision, investor coverage changes; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate RMSE, calibration, holiday holdout and cost sensitivity; Calendar- and sign-normalized flow innovations lower one-week USD/JPY realized-volatility RMSE by 10% versus raw weekly flow and volatility history. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
