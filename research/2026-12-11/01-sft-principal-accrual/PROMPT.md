# PROMPT — Settlement-Aware SFT Principal Accrual Reconstruction
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for US/EU repo and equity lending.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Replaying settled principal under approved accrual terms reduces adjudicated dollar errors by 25% versus booked-notional billing, with no missed seeded exceptions.
DATA: trade ID × settlement leg × day: signed cash, quantities, contractual accrual start/end basis, correction versions, rate and invoice
CLOCK: At daily close use confirmed events and approved terms recorded before close; later correction produces a new version.
MATH: A=Σ_d P_d r_d Δ_d; P_d is contract-eligible principal in dollars, r_d annual rate, Δ_d day-count fraction; P_d≥0 and no duplicate cash movements.
BASELINE: Booked notional times daily rate
CANDIDATE: Event-sourced decimal accrual ledger
RISK: Partial start, reversed payment, failed end leg, contractual trade-date exception; do not assume settled basis always applies.
GATE: Dollar MAE and exception precision; ≥25% lower adjudicated absolute error and 100% seeded principal errors detected.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
