# SPEC — CCP Cash-Margin Remuneration Opportunity Cost
ID QMG-20261211-08; A — Securities finance; US cleared repo; status draft.
## Decision and falsification
Cash posted as margin may earn different interest than its marginal funding cost; ignoring remuneration distorts cash-versus-security choices.
H1: Accrual-aware choice lowers approved collateral carry 5% relative to fixed cash preference at identical margin coverage.
H0: Fixed cash fraction is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
min_x x(r_f−r_c)Δ + Σ_i y_i c_i Δ + transfer_cost; x cash dollars, r_f funding rate, r_c credited margin rate, y_i eligible securities market value, c_i opportunity rate; x+Σ_i(1−h_i)y_i≥M.
## Inputs and clocks
member × margin account × day: balances, credited rates, value dates, eligible securities, haircuts, treasury rates. Before authorized daily collateral decision; only published terms and available balances; reconcile realized credits later. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Fixed cash fraction; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Linear collateral carry optimization; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Net carry, credit residual and coverage; ≥5% lower cost, zero coverage breaches.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Interest treatment varies by account/CCP; do not assume SOFR remuneration or access to all collateral.
## Economics
Illustrative only: total 24-month project cost $140k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $100k after 6 months. Lever: $400m average eligible balance × 2.5bp net savings = $100k/year. Base ROI 7.1%, 50% benefit ROI -46.4%, zero benefit −100%; break-even annual benefit $93.3k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.
