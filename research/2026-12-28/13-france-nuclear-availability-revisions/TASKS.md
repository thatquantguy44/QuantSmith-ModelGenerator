# French nuclear availability revision and power hedge

Q27-13 | B — Domestic & Global Markets | France and adjacent European power markets

- [ ] T1 / REQ-Q27-13-02 — BLOCKED: obtain and document coverage/rights for Forward power quotes, outage announcement archive if licensed, fuel/CO2 curves; verify RTE public generation is verified; archival timestamped planned availability messages remain an acquisition gate. and clock At first publication of unit availability notice; delivered generation only becomes label after delivery. DoD: source manifest and sample field lineage independently reviewed.
- [ ] T2 / AC-Q27-13-02 — BLOCKED: implement as-of adapter; test Using actual outage duration as feature, missing canceled notices, correlated weather. DoD: future rows rejected and historical population preserved.
- [ ] T3 / REQ-Q27-13-01 — BLOCKED: implement Seasonal spread plus lagged actual nuclear generation and synthetic golden outcomes for z_t,h=sum_u [A_u,t(h)-A_u,t-1(h)]; spread_h=a+b*z_t,h+c*load_forecast+d*fuel+e; A expected MW per unit for delivery h, aggregate comparable MW; hedge size constrained by approved exposure and executable liquidity. DoD: independently replicated baseline.
- [ ] T4 / REQ-Q27-13-03 — BLOCKED: implement Release-aligned availability revision local projections and negative fixture: An outage extension announced after decision cannot alter earlier forecast. DoD: fail-closed test and typed output.
- [ ] T5 / AC-Q27-13-01 — BLOCKED: run untouched comparison; 10% lower forward spread MAE on held-out winters; 5% lower hedge RMSE after spreads. DoD: signed metrics report with intervals, capacity and costs.
- [ ] T6 / NFR-Q27-13-01 — BLOCKED: benchmark and shadow; High; historical outage vintages and forwards needed. DoD: reviewed logs, rollback and explicit human approval.
No executable task has been completed; these are design tasks.
