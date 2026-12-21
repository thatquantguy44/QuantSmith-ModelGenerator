# 08 — Locate Request Expiry Censoring and Latent Demand Lifetime

**A — Securities finance | US stock loan | Priority 90/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory request_id, open_at, explicit_cancel_at, fill_at, administrative_expiry_at, followup_label, requested_qty; obtain rights for Market borrow supply/fee history if licensed. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Feature cutoff at request arrival or decision; subsequent reopen and cancellation are labels, not predictors. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Treat expiry as cancellation; independent reference check and same universe. T04: implement Competing-risk survival with censored requests; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Expiry followed by fill, duplicate request, informative expiry; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate Integrated Brier, calibration, cost-weighted reservation error; Competing-risk model reduces 60-minute active-demand Brier score by 10% versus expiry-as-cancel, verified against independent follow-up labels. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
