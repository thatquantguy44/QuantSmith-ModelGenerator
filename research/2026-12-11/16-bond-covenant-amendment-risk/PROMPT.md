# PROMPT — US Corporate Bond Covenant Amendment Risk
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for US corporate credit.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Evidence-coded amendments improve twelve-month adverse credit-event Brier score 10% over rating/leverage baseline.
DATA: issuer × issue × indenture version: executed/amended documents, filing timestamps, approved clause taxonomy, credit events
CLOCK: At filed amendment timestamp and independently approved mapping; future agreement or outcome excluded.
MATH: logit p=α+βΔC+γZ; ΔC vector of approved clause-state changes, Z pre-event credit covariates; no inferred legal effect from extraction alone.
BASELINE: Rating/leverage logistic
CANDIDATE: Clause-difference extraction + hierarchical hazard
RISK: Amendments endogenous to distress; missing exhibits and applicability, legal uncertainty; avoid causal claim.
GATE: Brier, calibration, ≥98% clause evidence precision; ≥10% Brier gain and no unsupported clause classification.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
