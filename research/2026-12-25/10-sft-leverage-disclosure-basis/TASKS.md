# 10 — SFT leverage disclosure measurement-basis normalization

Category: A — Securities finance | Geography: Global bank balance sheets

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-10-01: verify historical access and rights for Pillar 3 LR2, accounting reconciliation, reporting basis and public release timestamps; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-10-01: implement point-in-time joins and fixtures for quarter-end switches to averaging; unchanged economics with changed convention; done when future-record injection is rejected.
- [ ] T3 / REQ-10-02: implement independent calculation for D_i=E_i/A_i where E SFT leverage exposure, A comparable total leverage exposure; compare changes only within identical reporting basis and scope, else use [L,U] if independently disclosed; never infer daily data from snapshots.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-10-03: freeze rank raw disclosed SFT exposure ratios, implement evidence-backed basis classification and matched panel; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-10-01: measure 98% basis extraction precision; 20% fewer adjudicated false rank changes; no invented daily exposure; include transaction-cost sensitivity using 700 avoided reviews × $100 net solely as scenario.
- [ ] T6 / AC-10-02: independent review of mixing jurisdictions, retroactive reporting bases, missing banks; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
