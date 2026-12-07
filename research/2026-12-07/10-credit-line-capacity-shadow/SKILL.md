---
name: credit-line-capacity-shadow
description: "Research Counterparty Credit-Line Capacity Allocation under Loan Demand with point-in-time evidence and falsifiable evaluation."
---
# Skill — A10 — Counterparty Credit-Line Capacity Allocation under Loan Demand
Trigger: High-fee transactions can consume scarce approved credit capacity and crowd out better risk-adjusted opportunities.
Prerequisites: source rights, decision clock, approved constraints and schema (loan request, available inventory, fee, stressed marginal exposure coefficient, approved line and usage, response outcome).
1. Verify At request arrival only approved current limits and observed quote; include rejects, cancellations and future-demand uncertainty. and archive source/vintage.
2. Generate line reduced before quote expiry, concurrent requests, no eligible capacity; record expected negative outcome.
3. Build Highest net fee per security then hard credit cap with matched costs; implement Constrained LP/MILP with dual credit shadow prices only after baseline gate.
4. Evaluate net contribution USD, credit usage, fill rate, opportunity regret; stress Marginal exposure not always additive; conservative approved approximation then exact check.; compare Stochastic lookahead with robust line usage and acceptance probabilities only if justified.
5. Stop if ≥5% higher cost-adjusted contribution with zero incremental limit breaches; noninferior fill rate is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.
