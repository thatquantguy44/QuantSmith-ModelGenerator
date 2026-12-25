# 04 — Repo end-date alignment netting value

Category: A — Securities finance | Geography: US cleared Treasury repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-04-01: verify historical access and rights for eligible quotes, signed settlement legs, clearing acceptance, maturity alternatives, cash needs and movement fees; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-04-01: implement point-in-time joins and fixtures for opposite legs on different dates cannot net; no feasible alternative; done when future-record injection is rejected.
- [ ] T3 / REQ-04-02: implement independent calculation for min_x sum_j c_j x_j + k sum_d |b_d+sum_j a_dj x_j|; x_j binary quote selection, sum x=1, a signed par by settlement date and security, b existing eligible net obligations, k movement cost; enforce cash ladder, legal netting sets and approved tenor.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-04-03: freeze lowest all-in quote without movement cost, implement mixed-integer date-specific netting objective; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-04-01: measure 5% lower modeled all-in costs with zero hard violations; match independent CCP obligation replay; include transaction-cost sensitivity using $500m eligible average notional × 2 bp annual net solely as scenario.
- [ ] T6 / AC-04-02: independent review of future trades, assumed clearing acceptance, mismatched CUSIPs; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
