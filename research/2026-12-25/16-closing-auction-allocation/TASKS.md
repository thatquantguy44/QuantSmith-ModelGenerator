# 16 — US closing auction imbalance-aware execution allocation

Category: B — Domestic/global quant | Geography: US equities microstructure

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-16-01: verify historical access and rights for timestamped imbalance messages, quotes, closing auction prints, fees, eligible order outcomes; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-16-01: implement point-in-time joins and fixtures for late message, halt, no auction fill; done when future-record injection is rejected.
- [ ] T3 / REQ-16-02: implement independent calculation for min_x E[C_pre(Q-x)+C_cross(x)+k unfilled] + lambda ES(loss); Q signed order size, x auction allocation same sign with |x|<=|Q|, participation and deadlines enforced; model impact and fill separately.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-16-03: freeze fixed percentage auction allocation, implement constrained quantile impact model; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-16-01: measure 5% lower all-in implementation shortfall; fill noninferiority within 2pp, no cutoff breaches; include transaction-cost sensitivity using $500m annual eligible executed notional × 2 bp net solely as scenario.
- [ ] T6 / AC-16-02: independent review of future imbalance updates, assuming own order has no impact, selection of filled orders; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
