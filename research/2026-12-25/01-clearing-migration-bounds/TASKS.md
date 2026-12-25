# 01 — Cleared repo adoption versus genuine migration

Category: A — Securities finance | Geography: US Treasury repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-01-01: verify historical access and rights for ISDA-Actrix monthly cleared ADV; harmonized OFR total and uncleared turnover, venue coverage and counting basis; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-01-01: implement point-in-time joins and fixtures for No migration with identical observed turnover increase; incompatible gross/net definitions; done when future-record injection is rejected.
- [ ] T3 / REQ-01-02: implement independent calculation for M in [max(0,C1-C0-G), min(C1,U0)] under no cleared exits, where C is comparable cleared turnover, U0 initial uncleared turnover, G upper bound on new cleared flow; relax no-exit assumption in sensitivity.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-01-03: freeze trailing cleared share, implement interval accounting + constrained panel; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-01-01: measure 10% lower next-month share MAE; 90% synthetic migration-bound coverage; do not identify participants; include transaction-cost sensitivity using 1000 annual capacity reviews × $100 net solely as scenario.
- [ ] T6 / AC-01-02: independent review of double-counted matched legs; inconsistent ADV denominators; unknown entry; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
