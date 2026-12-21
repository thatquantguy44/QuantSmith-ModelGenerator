---
name: settlement-agent-common-dependency
description: Research settlement agent common dependency with point-in-time evidence and falsification.
---

# 04 — Shared Settlement-Agent Concentration Stress

**A — Securities finance | US cleared and bilateral repo | Priority 94/100 | Proposal only**

Trigger when analyst requests Shared Settlement-Agent Concentration Stress. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate obligation_id, confirmed_agent_id, route_share, notional, capacity, service_status, delay_label against schema and clock: Agent mappings must be known and authorized before stress date; incident outcomes are labels. (2) Compute For known route weights a_ig>=0 summing to 1, load L_g=sum_i a_ig N_i; scenario delay D_s=sum_i N_i min(1,sum_g a_ig d_gs). Optimize permitted route weights under agent capacity, cost and legal constraints; unknown edges yield bounds not inferred facts. (3) compare Counterparty notional HHI and Bipartite confirmed-dependency stress, challenger Robust flow under correlated capacity outages. (4) Run Missing agent mapping, double-counted routes, capacity breach; assess Delay recall at fixed alert rate, weighted delays, route cost. (5) Report evidence, constraints, scenario economics and go/no-go: Improve recall of observed delayed obligations by 10 percentage points at a fixed alert budget over counterparty-only concentration, with no invented agent links. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).
