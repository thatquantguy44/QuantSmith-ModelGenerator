# PROMPT — Poland EU Recovery Disbursement to Construction Backlog
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for Poland, Central European infrastructure equities.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Payment and milestone states improve two-quarter contractor order-book growth forecast MAE 10% over announced funding totals.
DATA: project/milestone × dated decision × issuer: payment request, authorization, actual disbursement, award, backlog, EUR/PLN
CLOCK: At publication of official decision; do not treat approval as cash receipt.
MATH: B_it=Σ_p e_ip Σ_s a_ps 1(status_s known≤t); e pre-event exposure weight, a EUR authorized/disbursed amount, separate states to avoid double count; estimate growth vs B.
BASELINE: Announced national program total plus lagged backlog
CANDIDATE: Multi-state milestone ledger and distributed lag panel
RISK: No reliable allocation to specific company; avoid double counting amendments; staggered macro confounding.
GATE: Backlog MAE, evidence-state precision ≥98%; ≥10% MAE improvement across issuer holdouts.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
