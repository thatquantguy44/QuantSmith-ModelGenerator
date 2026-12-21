---
name: australia-approval-conversion
description: Research australia approval conversion with point-in-time evidence and falsification.
---

# 12 — Australian Building Approval-to-Commencement Conversion and Supplier Demand

**B — Domestic/global quant | Australian equities and macro | Priority 96/100 | Proposal only**

Trigger when analyst requests Australian Building Approval-to-Commencement Conversion and Supplier Demand. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate region, building_type, approval_count, commencements, completion_count, release_version, issuer geography against schema and clock: Monthly approvals and quarterly building activity only at first release; Sep-quarter activity scheduled Jan 13 2027 excluded. (2) Compute Let A_rt approvals cohort; S_rt=sum_{k=0}^K A_r,t-k p_rk + u_rt, p>=0, sum_k p<=1, u captures unmatched series/revisions not assumed cancellations. Exposure F_i=sum_r w_ir S_rt with predetermined weights. (3) compare Lagged approvals and prior starts and Constrained distributed-lag cohort model, challenger Hierarchical state space with cohort attrition and vintage error. (4) Run Revised approvals, inconsistent units, incomplete quarter, seasonal change; assess RMSE, MAE, cohort mass conservation. (5) Report evidence, constraints, scenario economics and go/no-go: Cohort conversion model reduces next-two-quarter starts RMSE by 10% versus lagged approvals regression. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).
