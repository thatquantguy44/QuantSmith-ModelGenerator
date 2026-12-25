# 18 — US gas takeaway network binding capacity

Category: B — Domestic/global quant | Geography: US commodities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-18-01: verify historical access and rights for EIA pipeline vintages, in-service dates, production, demand, regional prices, outage and firm capacity where licensed; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-18-01: implement point-in-time joins and fixtures for announced but not commissioned segment; outage; disconnected node; done when future-record injection is rejected.
- [ ] T3 / REQ-18-02: implement independent calculation for min_f sum_e c_e f_e + sum_n p_n u_n; flow conservation A f+s+u=d, 0<=f_e<=K_e effective capacity, u>=0 unmet demand; dual node price gap proxy, not executable quote.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-18-03: freeze production and seasonal price history, implement min-cost network flow plus residual regression; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-18-01: measure 10% lower basis MAE; mass balance and capacity constraints always pass; include transaction-cost sensitivity using $200m equivalent monitored commodity exposure × 4 bp net solely as scenario.
- [ ] T6 / AC-18-02: independent review of future project status, double-counted parallel segments, contractual capacity unknown; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
