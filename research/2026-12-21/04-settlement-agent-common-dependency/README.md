# 04 — Shared Settlement-Agent Concentration Stress

**A — Securities finance | US cleared and bilateral repo | Priority 94/100 | Proposal only**

## Problem and value
Different counterparties can depend on the same settlement agent; diversification by legal name may miss common operational constraints. Decision value: 400 avoided delayed obligations × $250 net processing/contingency cost/year (hypothetical).

## Hypothesis and mathematics
Improve recall of observed delayed obligations by 10 percentage points at a fixed alert budget over counterparty-only concentration, with no invented agent links.

For known route weights a_ig>=0 summing to 1, load L_g=sum_i a_ig N_i; scenario delay D_s=sum_i N_i min(1,sum_g a_ig d_gs). Optimize permitted route weights under agent capacity, cost and legal constraints; unknown edges yield bounds not inferred facts.

## Data and decision time
Domain fields: obligation_id, confirmed_agent_id, route_share, notional, capacity, service_status, delay_label. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Agent mappings must be known and authorized before stress date; incident outcomes are labels.

- [Public foundation](https://www.frbservices.org/resources/financial-services/fedwire-securities-resources/fedwire-securities-service-schedule-fedpayments-manager-securities-hours-availability/) — Fedwire publishes message-specific cutoffs and may extend them; historic extensions must be separately archived.
- [Public foundation](https://dtcclearning.com/products-and-services/fixed-income-clearing/clearing-fund-management-cfm.html) — FICC deposit/withdrawal/substitution interface is documented; member records are not public.
Licensed: Public service/provider documentation, licensed reference entity data. Permissioned: Approved settlement route map, incident history and alternative access.

## Methods and evaluation
Primary gate (preregister): Improve recall of observed delayed obligations by 10 percentage points at a fixed alert budget over counterparty-only concentration, with no invented agent links. Metrics: Delay recall at fixed alert rate, weighted delays, route cost. Compare Counterparty notional HHI vs Bipartite confirmed-dependency stress vs Robust flow under correlated capacity outages with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Missing agent mapping, double-counted routes, capacity breach. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $155k; launch month 7; annual net operating benefit $100k, assumption 400 avoided delayed obligations × $250 net processing/contingency cost/year. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = -8.6%; 50% realization -54.3%; zero benefit −100%; break-even annual benefit $109.4k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: High / medium; route data required. Publication contribution: Operational common-factor exposure distinct from credit concentration; academic novelty unproven. Archive distinction: Cyber recovery chose alternative paths after outage; this measures ex ante common-agent dependencies across otherwise diversified names.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using networkx, scipy, cvxpy; shared PIT/source/economics modules. BLOCKED for empirical validation: Public service/provider documentation, licensed reference entity data; Approved settlement route map, incident history and alternative access. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
