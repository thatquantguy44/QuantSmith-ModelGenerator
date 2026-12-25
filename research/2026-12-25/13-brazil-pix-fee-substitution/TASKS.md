# 13 — Brazil Pix payment substitution and bank fee income

Category: B — Domestic/global quant | Geography: Brazil financial equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-13-01: verify historical access and rights for BCB Pix transactions, traditional payment volume, bank fee segment filings, bank customer counts; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-13-01: implement point-in-time joins and fixtures for Pix increases while total payments grow; unknown bank exposure; done when future-record injection is rejected.
- [ ] T3 / REQ-13-02: implement independent calculation for fee_it=alpha_i+beta exposure_i0*PixShare_t+gamma X_it+e; exposure fixed pre-period, PixShare comparable transaction share, X rate, activity and bank mix; fees normalized by active customers where disclosed.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-13-03: freeze lagged fee growth and economic activity, implement fixed-effects exposure panel; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-13-01: measure 10% lower fee-income MAE; causal language only with credible exogeneity and placebo tests; include transaction-cost sensitivity using $150m monitored bank equity exposure × 6 bp assumed net solely as scenario.
- [ ] T6 / AC-13-02: independent review of national totals assigned to firms, missing baseline payment categories, survivorship; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
