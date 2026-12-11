# PROMPT — SOFR Volume-Median Influence and Clearing-Mix Sensitivity
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for US Treasury repo benchmark risk.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Public percentile-based sensitivity bands improve next-release SOFR move calibration versus rate persistence; microdata counterfactuals explicitly conditional.
DATA: business day × rate percentile: published SOFR quantiles/volume; optional eligible transaction rates/weights
CLOCK: After actual benchmark release; freeze vintage and model next release; no intraday assumption.
MATH: m=inf{r:F_w(r)≥0.5}; F_w(r)=Σ_j v_j1(r_j≤r)/Σv_j; perturbed F=(1−a)F+aG for added-volume share a∈[0,1], scenario CDF G.
BASELINE: Persistence and trailing median move
CANDIDATE: Partial-identification bounds using published quantiles
RISK: Quantile interpolation not identified; compositional filtering, unknown G, benchmark revisions; compare wide honest bounds.
GATE: Interval coverage at least 90% for nominal 90% bands and ≥10% lower interval score vs baseline; no claim of exact influence with aggregates.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
