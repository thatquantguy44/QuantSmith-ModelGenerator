# PLAN — Mutual Fund Capital-Gain Distribution Tax Drag Nowcast
B — Domestic/global quant | US taxable fund allocation | ID 15
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed fund_capital_gain_distribution features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: fund filings, announced estimates and dates, distribution outcomes, NAV, turnover; use only public announcements available before allocation.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline prior-year distribution yield; candidate hierarchical two-part distribution-size model; advanced interval forecast with flows and embedded gains uncertainty. Compare same decision universe, costs and constraints. D_i=G_i/N_i; G=USD distributable realized gains after applicable offsets, N=shares; estimated tax drag τD/P with assumed tax rate τ and NAV P; uncertainty if tax basis unknown.
## Controls
Stress holdings market value not tax basis; tax treatment varies. Fixture: announcement after decision; zero distribution fund. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. medium/high for public estimates.
