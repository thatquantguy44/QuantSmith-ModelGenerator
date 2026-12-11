# PROMPT — CCP Cash-Margin Remuneration Opportunity Cost
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for US cleared repo.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Accrual-aware choice lowers approved collateral carry 5% relative to fixed cash preference at identical margin coverage.
DATA: member × margin account × day: balances, credited rates, value dates, eligible securities, haircuts, treasury rates
CLOCK: Before authorized daily collateral decision; only published terms and available balances; reconcile realized credits later.
MATH: min_x x(r_f−r_c)Δ + Σ_i y_i c_i Δ + transfer_cost; x cash dollars, r_f funding rate, r_c credited margin rate, y_i eligible securities market value, c_i opportunity rate; x+Σ_i(1−h_i)y_i≥M.
BASELINE: Fixed cash fraction
CANDIDATE: Linear collateral carry optimization
RISK: Interest treatment varies by account/CCP; do not assume SOFR remuneration or access to all collateral.
GATE: Net carry, credit residual and coverage; ≥5% lower cost, zero coverage breaches.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
