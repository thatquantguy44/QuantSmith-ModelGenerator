# Mexico fuel excise stimulus and inflation pass-through

Q27-14 | B — Domestic & Global Markets | Mexico macro, local inflation-linked rates and FX

## Hypothesis
10% lower next-month fuel CPI RMSE; causal pass-through only with credible instruments/pretrends.

## Formulation
net_tax_t=statutory_IEPS_t-stimulus_t; Delta p_t=a+b Delta wholesale_t+c Delta net_tax_t+d FX_t+e; all pesos/liter on matching fuel grade; estimate CPI contribution via then-published weights, not assume full pass-through.

REQ-Q27-14-01: implement Distributed lag by fuel grade and region against Oil/FX and lagged headline inflation.
REQ-Q27-14-02: enforce At gazette publication, effective date separately tracked; CPI only after actual release.
REQ-Q27-14-03: reproduce Diesel stimulus must not be applied to gasoline or wrong effective week.
NFR-Q27-14-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-14-01: 10% lower next-month fuel CPI RMSE; causal pass-through only with credible instruments/pretrends.
AC-Q27-14-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: Official decree for Dec 5–11 confirms grade-specific stimulus and rates; full vintage archive and CPI inputs still to assemble. Licensed: Local inflation swap/bond executable quotes, wholesale fuel series if licensed. Permissioned: Optional approved inflation hedge limits.
Risks: Endogenous stimulus response, future revisions, mixing retail price and pre-tax cost.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 110; annual benefit 90 net of incremental execution frictions, launch delay 5 months; driver $180m monitored rates exposure x 5 bp annual decision value. Undiscounted ROI = (B*(24-d)/12-C)/C = +29.5%; at 50% benefit -35.2%; zero benefit -100%; break-even annual benefit 69.5k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
