# PROMPT — Loan Minimum-Fee and Invoice Aggregation Assurance
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for Global agent securities lending.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Contract-scope-aware aggregation catches all seeded minimum-fee misapplications and cuts verified invoice adjustment dollars 20%.
DATA: invoice group × contract × loan line: accruals, currency, group key, minimum fee, rounding convention, amendments
CLOCK: At invoice generation using effective approved schedule known by cutoff.
MATH: I_g=max(m_g,Σ_{i∈g} a_i) if approved group rule; m minimum dollars, a unrounded accrual; otherwise approved per-line rule; apply currency rounding once at defined boundary.
BASELINE: Round each line and sum
CANDIDATE: Decimal contractual grouping evaluator
RISK: Minimum may not apply to credits, netting or all counterparties; missing schedule means abstain.
GATE: Adjustment dollar MAE, exact cent matches; ≥20% fewer verified errors and all seeded boundary cases caught.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
