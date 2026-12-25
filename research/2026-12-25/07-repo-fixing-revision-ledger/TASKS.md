# 07 — Repo benchmark same-day revision reconciliation

Category: A — Securities finance | Geography: US floating repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-07-01: verify historical access and rights for initial/revised benchmark timestamps, contract fixing policy, principal and accrual days; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-07-01: implement point-in-time joins and fixtures for revision after cutoff; contract first-fixing-only; duplicate revision event; done when future-record injection is rejected.
- [ ] T3 / REQ-07-02: implement independent calculation for Delta A=sum_d N_d alpha_d (r_final,d-r_used,d) 1{contract permits revision}; N principal, alpha year fraction, r versioned rate; final selection follows contract and timestamp, not always latest.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-07-03: freeze overwrite fixing with latest observation, implement bitemporal decimal rate revision ledger; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-07-01: measure 100% seeded prohibited revisions detected; 20% lower verified adjustment costs; include transaction-cost sensitivity using 600 avoided adjustments × $125 net solely as scenario.
- [ ] T6 / AC-07-02: independent review of final-vintage overwrite, missing original snapshots, revisions after invoice lock; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
