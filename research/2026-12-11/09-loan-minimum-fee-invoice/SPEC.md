# SPEC — Loan Minimum-Fee and Invoice Aggregation Assurance
ID QMG-20261211-09; A — Securities finance; Global agent securities lending; status draft.
## Decision and falsification
Per-line versus per-invoice minima and currency rounding can cause systematic billing errors even with correct rates and quantities.
H1: Contract-scope-aware aggregation catches all seeded minimum-fee misapplications and cuts verified invoice adjustment dollars 20%.
H0: Round each line and sum is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
I_g=max(m_g,Σ_{i∈g} a_i) if approved group rule; m minimum dollars, a unrounded accrual; otherwise approved per-line rule; apply currency rounding once at defined boundary.
## Inputs and clocks
invoice group × contract × loan line: accruals, currency, group key, minimum fee, rounding convention, amendments. At invoice generation using effective approved schedule known by cutoff. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Round each line and sum; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Decimal contractual grouping evaluator; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Adjustment dollar MAE, exact cent matches; ≥20% fewer verified errors and all seeded boundary cases caught.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Minimum may not apply to credits, netting or all counterparties; missing schedule means abstain.
## Economics
Illustrative only: total 24-month project cost $85k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $90k after 3 months. Lever: 1,500 invoice exceptions × $60 avoidable net cost = $90k/year. Base ROI 85.3%, 50% benefit ROI -7.4%, zero benefit −100%; break-even annual benefit $48.6k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.
