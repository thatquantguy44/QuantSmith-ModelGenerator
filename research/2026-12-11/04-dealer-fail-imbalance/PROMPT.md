# PROMPT — Primary-Dealer Receive/Deliver Fail Imbalance Monitor
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for US Treasury and agency funding.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Lagged signed asymmetry improves next-report-week gross-fail tail warning pinball loss 10% over gross fails alone.
DATA: week × asset category: cumulative receive/deliver fails, financing volume, release date and revisions
CLOCK: First public release after reporting week; forecast next not-yet-published week.
MATH: S_t=(R_t−D_t)/(R_t+D_t+ε); R,D weekly reported dollar fails; ε>0; Q_.9(log(1+R_next+D_next)) estimated with lagged S and volume.
BASELINE: Trailing gross fails quantile
CANDIDATE: Quantile regression with lagged normalized imbalance
RISK: Fails include outright trades; no inferred dealer identity or causal direction; test category breaks and zero totals.
GATE: Pinball loss, alert precision; ≥10% improvement at same false alert rate.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
