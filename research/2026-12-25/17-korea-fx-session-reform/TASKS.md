# 17 — Korean won 24-hour session price discovery

Category: B — Domestic/global quant | Geography: Korea FX

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-17-01: verify historical access and rights for BOK reform notices, synchronized spot/NDF quotes and fees, calendar, macro releases; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-17-01: implement point-in-time joins and fixtures for holiday session, zero depth, noncomparable NDF maturity; done when future-record injection is rejected.
- [ ] T3 / REQ-17-02: implement independent calculation for delta p_on,t=alpha(p_off,t-1-p_on,t-1-basis_t)+sum beta_k delta p_t-k+e; p synchronized log spot-equivalent quotes, basis adjusts NDF maturity/carry; only executable overlapping sessions; no cross-venue parity assumption.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-17-03: freeze fixed local-session hedge timing, implement session-specific error-correction model; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-17-01: measure 10% lower out-of-sample hedge slippage RMSE at comparable fill and size; placebo reform dates; include transaction-cost sensitivity using $100m annual hedge turnover × 10 bp assumed net solely as scenario.
- [ ] T6 / AC-17-02: independent review of asynchronous stale quotes, future session returns, simultaneous reforms; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
