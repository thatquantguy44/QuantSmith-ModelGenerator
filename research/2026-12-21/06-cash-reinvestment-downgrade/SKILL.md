---
name: cash-reinvestment-downgrade
description: Research cash reinvestment downgrade with point-in-time evidence and falsification.
---

# 06 — Cash-Collateral Reinvestment Downgrade Liquidation Policy

**A — Securities finance | US agency securities lending | Priority 92/100 | Proposal only**

Trigger when analyst requests Cash-Collateral Reinvestment Downgrade Liquidation Policy. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate holding_id, rating event, policy version, position, executable quotes, liquidity needs, approved deadline against schema and clock: Rating action and rule version must be known at decision; executable bid/offer at sale, not future realized price. (2) Compute Choose sales x_it in units; min E[sum_t,i (s_it x_it + eta_i x_it^2)+lambda shortfall_t] with cumulative sales meeting verified disposition deadline D_i, x<=held, cash>=redemption floor, and no purchases of ineligible assets. s is spread cost USD/unit; eta impact USD/unit^2. (3) compare Immediate sale on confirmed downgrade and Deadline-constrained liquidation schedule, challenger Stochastic impact and liquidity optimization. (4) Run Mandatory immediate sale, gap risk, no bids, unavailable exemption; assess Net liquidation cost, mandate violations, stressed cash shortfall. (5) Report evidence, constraints, scenario economics and go/no-go: Within approved policy windows reduce stressed liquidation cost by 10% without any mandate or liquidity violation relative to immediate sale. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).
