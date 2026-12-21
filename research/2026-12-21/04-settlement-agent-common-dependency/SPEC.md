# 04 — Shared Settlement-Agent Concentration Stress

**A — Securities finance | US cleared and bilateral repo | Priority 94/100 | Proposal only**

## Testable economics
Different counterparties can depend on the same settlement agent; diversification by legal name may miss common operational constraints.
H1: Improve recall of observed delayed obligations by 10 percentage points at a fixed alert budget over counterparty-only concentration, with no invented agent links.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
For known route weights a_ig>=0 summing to 1, load L_g=sum_i a_ig N_i; scenario delay D_s=sum_i N_i min(1,sum_g a_ig d_gs). Optimize permitted route weights under agent capacity, cost and legal constraints; unknown edges yield bounds not inferred facts.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $155k; launch month 7; annual net operating benefit $100k, assumption 400 avoided delayed obligations × $250 net processing/contingency cost/year. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = -8.6%; 50% realization -54.3%; zero benefit −100%; break-even annual benefit $109.4k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate obligation_id, confirmed_agent_id, route_share, notional, capacity, service_status, delay_label and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Counterparty notional HHI and Bipartite confirmed-dependency stress on matched decision sets. AC-02: Improve recall of observed delayed obligations by 10 percentage points at a fixed alert budget over counterparty-only concentration, with no invented agent links.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Missing agent mapping, double-counted routes, capacity breach.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: obligation_id, confirmed_agent_id, route_share, notional, capacity, service_status, delay_label. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Missing agent mapping, double-counted routes, capacity breach; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
