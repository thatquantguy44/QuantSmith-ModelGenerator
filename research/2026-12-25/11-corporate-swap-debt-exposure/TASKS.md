# 11 — Corporate interest-rate swap-adjusted debt exposure

Category: B — Domestic/global quant | Geography: US equities and credit

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-11-01: verify historical access and rights for debt and swap footnotes, benchmark, maturities, notional, cash interest expense, filing accession; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-11-01: implement point-in-time joins and fixtures for receive-fixed vs pay-fixed sign reversal; missing benchmark; expired swap; done when future-record injection is rejected.
- [ ] T3 / REQ-11-02: implement independent calculation for E_b=D_float,b+S_receive_fixed,b-S_pay_fixed,b; D and S are compatible benchmark reset notionals in bucket b; sign convention verified, no double count; scenario interest change=sum E_b delta r_b yearfraction.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-11-03: freeze reported floating debt share, implement evidence-backed reset-bucket bridge plus panel regression; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-11-01: measure 10% lower next-quarter interest-expense MAE; >=98% evidence precision; include transaction-cost sensitivity using $250m monitored exposure × 5 bp assumed annual net solely as scenario.
- [ ] T6 / AC-11-02: independent review of notional mistaken for fair value, hedges expire, current restated filings; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
