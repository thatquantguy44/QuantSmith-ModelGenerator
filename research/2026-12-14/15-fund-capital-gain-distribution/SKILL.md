---
name: fund-capital-gain-distribution
description: "Research procedure for Mutual Fund Capital-Gain Distribution Tax Drag Nowcast"
---
# SKILL — Mutual Fund Capital-Gain Distribution Tax Drag Nowcast
B — Domestic/global quant | US taxable fund allocation | ID 15
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Trigger: Estimate distribution risk before taxable allocations; no personalized tax advice.
1. Confirm hypothesis and authorized clock/fields: fund filings, announced estimates and dates, distribution outcomes, NAV, turnover; use only public announcements available before allocation..
2. Register sources and units; build fixture announcement after decision; zero distribution fund.
3. Calculate D_i=G_i/N_i; G=USD distributable realized gains after applicable offsets, N=shares; estimated tax drag τD/P with assumed tax rate τ and NAV P; uncertainty if tax basis unknown.
4. Reproduce prior-year distribution yield; implement hierarchical two-part distribution-size model; ablate interval forecast with flows and embedded gains uncertainty.
5. Evaluate ≥10% lower MAE and calibrated 80% interval coverage; no leakage; stress holdings market value not tax basis; tax treatment varies; report negative/inconclusive results.
6. Produce manifest, claims, metrics and HANDOFF. If data absent, BLOCKED, not invented. Reusable units/temporal and evaluation modules; no executable skill currently installed.
