# 14 — Mexico fuel excise stimulus and inflation pass-through

Category: B — Domestic & Global Markets | Priority 94/100 | Mexico macro, local inflation-linked rates and FX

## Problem and decision
Retail fuel price exposure to crude and currency shocks is moderated by changing weekly excise stimulus; forecast inflation with explicit tax wedge.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 10% lower next-month fuel CPI RMSE; causal pass-through only with credible instruments/pretrends. Otherwise fail or inconclusive for insufficient support. Business value: $180m monitored rates exposure x 5 bp annual decision value (hypothetical).

## Mathematical design
net_tax_t=statutory_IEPS_t-stimulus_t; Delta p_t=a+b Delta wholesale_t+c Delta net_tax_t+d FX_t+e; all pesos/liter on matching fuel grade; estimate CPI contribution via then-published weights, not assume full pass-through.

## Methods
Baseline: Oil/FX and lagged headline inflation. Suggested candidate: Distributed lag by fuel grade and region. Advanced challenger: State-dependent local projections with policy response endogeneity checks.

## Data and timing
Public: Official decree for Dec 5–11 confirms grade-specific stimulus and rates; full vintage archive and CPI inputs still to assemble.
Licensed: Local inflation swap/bond executable quotes, wholesale fuel series if licensed.
Permissioned: Optional approved inflation hedge limits.
Decision clock: At gazette publication, effective date separately tracked; CPI only after actual release.
Leakage/survivorship: Endogenous stimulus response, future revisions, mixing retail price and pre-tax cost.
- https://sidof.segob.gob.mx/notas/docFuente/5806737 — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 110; annual benefit 90 net of incremental execution frictions, launch delay 5 months; driver $180m monitored rates exposure x 5 bp annual decision value. Undiscounted ROI = (B*(24-d)/12-C)/C = +29.5%; at 50% benefit -35.2%; zero benefit -100%; break-even annual benefit 69.5k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: Medium; high public macro pilot. Publication potential: Fiscal absorption of commodity shocks; originality unverified. Novelty: Unlike Brazil inflation diffusion and tariff drawback: weekly administered excise wedge on fuel.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
