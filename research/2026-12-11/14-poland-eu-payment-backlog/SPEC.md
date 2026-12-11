# SPEC — Poland EU Recovery Disbursement to Construction Backlog
ID QMG-20261211-14; B — Domestic/global quant; Poland, Central European infrastructure equities; status draft.
## Decision and falsification
Announced funding is often mistaken for actual disbursement or project revenue.
H1: Payment and milestone states improve two-quarter contractor order-book growth forecast MAE 10% over announced funding totals.
H0: Announced national program total plus lagged backlog is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
B_it=Σ_p e_ip Σ_s a_ps 1(status_s known≤t); e pre-event exposure weight, a EUR authorized/disbursed amount, separate states to avoid double count; estimate growth vs B.
## Inputs and clocks
project/milestone × dated decision × issuer: payment request, authorization, actual disbursement, award, backlog, EUR/PLN. At publication of official decision; do not treat approval as cash receipt. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Announced national program total plus lagged backlog; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Multi-state milestone ledger and distributed lag panel; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Backlog MAE, evidence-state precision ≥98%; ≥10% MAE improvement across issuer holdouts.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
No reliable allocation to specific company; avoid double counting amendments; staggered macro confounding.
## Economics
Illustrative only: total 24-month project cost $115k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $90k after 5 months. Lever: 600 analyst hours × $120 + $18k assumed avoided errors = $90k/year. Base ROI 23.9%, 50% benefit ROI -38.0%, zero benefit −100%; break-even annual benefit $72.6k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.
