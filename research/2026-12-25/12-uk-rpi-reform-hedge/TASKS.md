# 12 — UK RPI reform liability hedge basis

Category: B — Domestic/global quant | Geography: UK rates and inflation derivatives

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-12-01: verify historical access and rights for DMO index-linked cash flows, ONS RPI/CPIH releases, liability index definition, reform announcement history, hedge quotes; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-12-01: implement point-in-time joins and fixtures for 8-month vs 3-month lag; CPI-linked liability; reform scenario shift; done when future-record injection is rejected.
- [ ] T3 / REQ-12-02: implement independent calculation for min_w sum_s p_s(L_s-H_s w)^2+sum c_j|w_j|; L liability cash flow under clause-specific inflation paths, H gilt/swap payoff matrix, w positions; duration, collateral and approved gross limits.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-12-03: freeze single RPI duration hedge, implement scenario cash-flow matched quadratic optimizer; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-12-01: measure 10% lower scenario hedge RMSE at same cost and liquidity; stress across reform basis paths; include transaction-cost sensitivity using $300m eligible hedge exposure × 3 bp assumed net solely as scenario.
- [ ] T6 / AC-12-02: independent review of known future realized RPI, mixing lag conventions, liability caps/floors omitted; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
