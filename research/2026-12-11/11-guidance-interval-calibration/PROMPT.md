# PROMPT — US Earnings Guidance Interval Calibration
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for US listed equities.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Issuer/sector-specific calibrated intervals improve next-quarter earnings interval score 10% over unadjusted guidance, at ≥70% coverage of eligible issuers.
DATA: issuer × metric × filing accession: guidance range, basis, fiscal period, release time, subsequent first reported outcome
CLOCK: After first verified public guidance; corrections become new events; outcome never input.
MATH: S_α(l,u;y)=(u−l)+(2/α)(l−y)_++(2/α)(y−u)_+; l,u calibrated bounds, y comparable reported metric, α nominal miscoverage; require l≤u.
BASELINE: Unadjusted guidance endpoints with stated nominal calibration assumption
CANDIDATE: Hierarchical conformal calibration stratified by metric and horizon
RISK: Non-GAAP definition changes, selective guidance and withdrawn guidance, fiscal periods; include delistings.
GATE: Interval score, empirical coverage, extraction precision ≥98%; ≥10% score improvement at ≥70% eligible coverage.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
