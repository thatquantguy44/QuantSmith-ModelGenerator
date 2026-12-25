# 19 — Norway petroleum fiscal FX conversion and NOK hedging

Category: B — Domestic/global quant | Geography: Norway FX/global macro

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-19-01: verify historical access and rights for Norges Bank monthly announcements and historical daily conversion schedule, FX quotes, oil and rates; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-19-01: implement point-in-time joins and fixtures for unchanged announcement; month-end holiday; negative amount; done when future-record injection is rejected.
- [ ] T3 / REQ-19-02: implement independent calculation for r_NOK,t+h=alpha+beta (F_t-E_{t-1}F_t)/ADV_t+gamma X_t+e; F signed announced daily conversion, ADV matched market turnover or omit normalization, X oil, rates, broad USD; use actual quote times.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-19-03: freeze oil/rates/FX autoregression, implement announcement surprise regression; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-19-01: measure 10% lower next-week hedge RMSE net spread; no attribution to intervention without identification; include transaction-cost sensitivity using $100m annual hedge turnover × 7 bp net solely as scenario.
- [ ] T6 / AC-19-02: independent review of using next-month announcement early, sign inversion, inferred actual intraday order timing; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
