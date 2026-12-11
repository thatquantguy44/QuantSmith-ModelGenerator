# SPEC — Tax-Aware Multi-Account Equity Rebalancing Under Wash-Sale Constraints
ID QMG-20261211-17; B — Domestic/global quant; US taxable portfolios with global equity exposures; status draft.
## Decision and falsification
Tracking error, transaction cost and cross-account tax-loss restrictions are often optimized independently.
H1: Tax-aware lot optimization reduces discounted after-tax implementation cost 10% versus periodic rebalancing at comparable tracking error.
H0: Periodic rebalance + separate loss harvesting is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
min_x (w(x)−w*)'Σ(w(x)−w*)+λ C(x)+η T(x); x lot trades, Σ covariance, C dollars trading cost, T discounted incremental tax dollars; scale λ,η to risk units, enforce turnover and approved wash-sale policy.
## Inputs and clocks
account × lot × daily trade: basis, holdings, purchases within review window, exposure mapping, tax assumptions. Before proposed rebalance using approved current and prior trades; future purchases controlled by explicit policy, not known future prices. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Periodic rebalance + separate loss harvesting; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Mixed-integer multi-account optimizer; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 After-tax terminal liquidation value, tracking error, violations; ≥10% cost improvement and zero seeded prohibited cases.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Substantially identical classification legally uncertain; household/account scope incomplete; deferred tax not permanent alpha.
## Economics
Illustrative only: total 24-month project cost $165k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $150k after 7 months. Lever: $100m illustrative eligible AUM × 15bp annual net tax/implementation value = $150k/year. Base ROI 28.8%, 50% benefit ROI -35.6%, zero benefit −100%; break-even annual benefit $116.5k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.
