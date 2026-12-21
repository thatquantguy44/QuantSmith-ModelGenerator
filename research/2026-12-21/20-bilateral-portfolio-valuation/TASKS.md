# 20 — Bilateral Portfolio Position Valuation Residual and Flow Bounds

**B — Domestic/global quant | Global developed/emerging equity and bond allocation | Priority 88/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory holder_economy, issuer_economy, asset_class, position, valuation_currency, release_vintage, return proxies; obtain rights for Country total return indices, sovereign bond duration and FX. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Use semiannual/annual observations only after IMF publication; December 2025 availability update Oct 7 2026; returns within reference window known at report publication. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Raw position change and lagged position; independent reference check and same universe. T04: implement Valuation-adjusted bounded residual panel; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Mirror double counting, FX sign, missing positions, offshore residence versus nationality; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate Position forecast MAE, interval coverage, aggregation reconciliation; Valuation-aware residual improves next-report-period external equity/debt exposure forecast MAE by 10% versus raw position changes. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
