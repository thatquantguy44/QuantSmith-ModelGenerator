# 09 — General-collateral basket latent composition bounds

Category: A — Securities finance | Geography: European sovereign GC repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-09-01: verify historical access and rights for versioned basket eligibility, public sovereign terms, yields, verified concentration caps, aggregate basket volume; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-09-01: implement point-in-time joins and fixtures for all collateral on one eligible bond; no caps; missing basket rule; done when future-record injection is rejected.
- [ ] T3 / REQ-09-02: implement independent calculation for min/max sum_i w_i d_i subject w_i>=0, sum w=1, w_i<=cap_i if verified, i in approved basket; d_i duration or stressed loss per unit; absent caps use broad simplex.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-09-03: freeze equal-weight basket duration, implement linear-program exposure bounds; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-09-01: measure 90%+ interval coverage on labeled holdout and 10% better interval score than broad simplex; abstain if no coverage evidence; include transaction-cost sensitivity using 500 risk reviews × $120 net solely as scenario.
- [ ] T6 / AC-09-02: independent review of assuming rates identify allocations, current eligibility applied retrospectively; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
