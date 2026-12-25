# 05 — Dual-class equity relative borrow scarcity

Category: A — Securities finance | Geography: US equity lending

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

- [ ] T1 / REQ-05-01: verify historical access and rights for historical share classes, rights, prices, lending fees and short interest vintages; done when sample schema and publication timestamps are independently confirmed.
- [ ] T2 / NFR-05-01: implement point-in-time joins and fixtures for nonfungible classes; issuer conversion announced after decision; done when future-record injection is rejected.
- [ ] T3 / REQ-05-02: implement independent calculation for g_it=log(P_A/P_B)-v_it; g_{t+5}=alpha+beta(f_A-f_B)_t+gamma X_t+e; v is predetermined rights/ratio adjustment, f annual fees, X liquidity and voting-event controls; no cross-class delivery unless authorized.; done when units and hand-computed fixtures reconcile.
- [ ] T4 / REQ-05-03: freeze lagged rights-adjusted price gap and liquidity, implement paired fixed-effects regression; done when reproducible manifests and out-of-sample predictions exist.
- [ ] T5 / AC-05-01: measure 10% lower five-day gap MAE; sign stability in issuer holdout; no causal claim without exogenous supply; include transaction-cost sensitivity using $100m eligible relative-value risk × 8 bp assumed net solely as scenario.
- [ ] T6 / AC-05-02: independent review of merger class conversion, current-only share class universe, short interest as borrow volume; shadow and governance approval.
All tasks BLOCKED for execution until T1 access/rights and labels verified; none claimed complete.
