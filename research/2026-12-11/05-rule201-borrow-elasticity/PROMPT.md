# PROMPT — Rule 201 Trigger and Stock-Loan Demand Elasticity
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for US listed equities.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Near-threshold matched trigger events improve next-day locate-arrival forecasts 10% over returns and volume alone; causal label only if diagnostics pass.
DATA: security × timestamp: official restriction activation, quote/trade history, locates, security master incl delistings
CLOCK: At verified trigger timestamp or next open; never use final intraday low to decide earlier.
MATH: Y_i=α+τT_i+f(x_i)+γZ_i+ε_i; x intraday minimum return relative to −10%, T official trigger status, Y next-session eligible locate count; restrict symmetric bandwidth and pre-event Z.
BASELINE: Return/volume Poisson count model
CANDIDATE: Threshold-local event panel with matching
RISK: Price crossing endogenous; repeated triggers, halts, exceptions and close-to-close misclassification.
GATE: Count deviance, fill noninferiority; ≥10% lower deviance, density/balance and placebo checks; otherwise predictive only.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
