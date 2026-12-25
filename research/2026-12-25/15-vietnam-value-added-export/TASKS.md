# 15 — Vietnam domestic value-added export exposure

Category: B — Domestic/global quant | Geography: Vietnam/Asian macro and equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-15-01: verify historical access and rights for OECD TiVA vintages, Vietnam sector exports and production, FX and issuer geography; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-15-01: implement point-in-time joins and fixtures for gross exports rise with lower domestic share; missing sector mapping; done when future-record injection is rejected.
- [ ] T3 / REQ-15-02: implement independent calculation for DVA_t=sum_s e_st theta_s,v; e sector gross exports, theta latest then-known domestic value-added share in [0,1]; scenario intervals for stale theta; no firm-level inference from country shares.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-15-03: freeze gross export growth, implement fixed-vintage value-added weighted export panel; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-15-01: measure 10% lower industrial value-added growth MAE; sensitivity to stale weights; include transaction-cost sensitivity using $100m monitored regional exposure × 7 bp assumed net solely as scenario.
- [ ] T6 / AC-15-02: independent review of using newest TiVA historically, sector mapping changes, reexports misclassified; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
