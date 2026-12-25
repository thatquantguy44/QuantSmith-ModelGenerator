# 20 — Panama Canal advance-slot option and freight exposure

Category: B — Domestic/global quant | Geography: Global shipping and commodities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-20-01: verify historical access and rights for Canal program announcements, booking availability, vessel classes, water restrictions, historical voyage and freight quotes; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-20-01: implement point-in-time joins and fixtures for unavailable slot, drought restriction, missed arrival window; done when future-record injection is rejected.
- [ ] T3 / REQ-20-02: implement independent calculation for min_a E[p_a + k T_a + fuel_a + penalty_a] subject a in eligible booking/wait/reroute choices; p reservation fee, k daily vessel cost, T elapsed days, fuel/penalty USD; respect draft and arrival windows.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-20-03: freeze always regular booking or wait, implement scenario discrete-choice cost model; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-20-01: measure 10% lower simulated voyage cost at equal deadline performance; validate wait quantiles; include transaction-cost sensitivity using 400 eligible voyages × $175 modeled net solely as scenario.
- [ ] T6 / AC-20-02: independent review of hindsight auction award, selection of completed voyages, route eligibility; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
