# 03 — Cash collateral reinvestment pool unitization dilution

Category: A — Securities finance | Geography: US securities lending

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-03-01: verify historical access and rights for pool holdings, approved NAV marks, participant subscriptions/redemptions, cash accrual and fees; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-03-01: implement point-in-time joins and fixtures for same-day contribution at stale NAV; negative redemption exceeding units; done when future-record injection is rejected.
- [ ] T3 / REQ-03-02: implement independent calculation for U'=U+F/n; A'=A+F; n=A/U; F signed owner cash flow, A pool NAV assets net liabilities, U units; U'>0, approved valuation cutoff and no unauthorized transfers.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-03-03: freeze allocate return by end-of-day cash balance, implement decimal unit ledger with cash flow timing; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-03-01: measure 100% seeded wealth transfers found; 20% lower reconciliation expense; zero unexplained units; include transaction-cost sensitivity using 1000 avoided errors × $100 net solely as scenario.
- [ ] T6 / AC-03-02: independent review of backdated subscriptions, corrected NAV, treating unavailable pool marks as known; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
