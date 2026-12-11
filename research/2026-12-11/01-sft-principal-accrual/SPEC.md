# SPEC — Settlement-Aware SFT Principal Accrual Reconstruction
ID QMG-20261211-01; A — Securities finance; US/EU repo and equity lending; status draft.
## Decision and falsification
Accrued balances may follow booked quantities rather than contract-defined settled principal during partial starts and returns.
H1: Replaying settled principal under approved accrual terms reduces adjudicated dollar errors by 25% versus booked-notional billing, with no missed seeded exceptions.
H0: Booked notional times daily rate is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
A=Σ_d P_d r_d Δ_d; P_d is contract-eligible principal in dollars, r_d annual rate, Δ_d day-count fraction; P_d≥0 and no duplicate cash movements.
## Inputs and clocks
trade ID × settlement leg × day: signed cash, quantities, contractual accrual start/end basis, correction versions, rate and invoice. At daily close use confirmed events and approved terms recorded before close; later correction produces a new version. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Booked notional times daily rate; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Event-sourced decimal accrual ledger; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Dollar MAE and exception precision; ≥25% lower adjudicated absolute error and 100% seeded principal errors detected.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Partial start, reversed payment, failed end leg, contractual trade-date exception; do not assume settled basis always applies.
## Economics
Illustrative only: total 24-month project cost $110k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $150k after 4 months. Lever: 1,000 adjudicated exceptions/year × $150 average avoidable loss net of review = $150k/year; no double-count with rate amendment auditor. Base ROI 127.3%, 50% benefit ROI 13.6%, zero benefit −100%; break-even annual benefit $66.0k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.
