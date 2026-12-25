# 06 — Callable bond collateral early-redemption risk

Category: A — Securities finance | Geography: US/Asian corporate repo collateral

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-06-01: verify historical access and rights for call schedules, notice timestamps, bond prices, eligible inventory, scenario issuer call probability; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-06-01: implement point-in-time joins and fixtures for callable but not called; notice cancelled; ineligible cash; done when future-record injection is rejected.
- [ ] T3 / REQ-06-02: implement independent calculation for min_x sum_s p_s [k_s x_s + penalty max(0,R-V_s)] + carry(x); V_s surviving eligible collateral after scenario call, R coverage, x authorized replacement schedule; never count unconfirmed cash as collateral.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-06-03: freeze final maturity only, implement discrete-time call hazard plus scenario buffer; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-06-01: measure 10% lower simulated coverage-shortfall expected shortfall at equal carry; no seeded breaches; include transaction-cost sensitivity using $400m eligible callable collateral × 2 bp assumed net solely as scenario.
- [ ] T6 / AC-06-02: independent review of using actual call date early, survivor-only bond master, confusion of notice and redemption; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
