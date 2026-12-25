# 02 — TIPS collateral index-ratio convention replay

Category: A — Securities finance | Geography: US Treasury collateral

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-02-01: verify historical access and rights for CUSIP, ratio schedule/vintage, clean price, accrual convention, haircut, independent reference mark; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-02-01: implement point-in-time joins and fixtures for I=1.25 and adjusted price input; deflation ratio below 1; done when future-record injection is rejected.
- [ ] T3 / REQ-02-02: implement independent calculation for V=q I (P+AI)/100 × (1-h); q original par, I published index ratio, P and AI unadjusted price and accrual per 100, h approved haircut. Reject adjusted inputs or unsupported convention; sum V>=required coverage.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-02-03: freeze nominal face value mark, implement typed decimal TIPS valuation adapter; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-02-01: measure 100% seeded ratio errors; 25% fewer adjudicated false alerts; cent reconciliation; include transaction-cost sensitivity using 800 avoided reviews × $150 net solely as scenario.
- [ ] T6 / AC-02-02: independent review of retroactive ratios, price already adjusted, maturity floor incorrectly applied before redemption; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
