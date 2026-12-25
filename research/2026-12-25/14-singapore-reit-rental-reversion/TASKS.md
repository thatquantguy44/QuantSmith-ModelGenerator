# 14 — Singapore REIT lease-expiry rental reversion

Category: B — Domestic/global quant | Geography: Singapore real estate equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-14-01: verify historical access and rights for SGX quarterly lease expiry schedules, rent reversion, occupancy, property type and NOI; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-14-01: implement point-in-time joins and fixtures for zero expiry despite higher spot rents; vacancy and incentives; done when future-record injection is rejected.
- [ ] T3 / REQ-14-02: implement independent calculation for Delta NOI=sum_b A_b p_b (r_new,b-r_old,b)(1-d_b) - incentives - incremental expenses; A expiring area, p renewal/reletting probability, d downtime fraction, r annual rent per area; 0<=p,d<=1.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-14-03: freeze lagged NOI and current occupancy, implement lease-cohort cash-flow bridge; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-14-01: measure 10% lower next-year NOI MAE; >=98% evidence mapping precision; include transaction-cost sensitivity using $200m monitored REIT exposure × 5 bp assumed net solely as scenario.
- [ ] T6 / AC-14-02: independent review of weighted-average lease expiry not actual schedule, hindsight rent, disposed properties; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
