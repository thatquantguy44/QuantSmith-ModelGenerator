# Parameterized research prompt — US Bank CRE Repricing versus Maturity Wall
**QMG-20261218-19 | B — Domestic/global quantitative research | US regional bank credit | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, US regional bank credit
DECISION: Separate contractual resets from balloon maturities in CRE stress monitoring.
H1: Improve four-quarter CRE delinquency Brier score 10% versus concentration/lagged delinquency.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: bank,quarter,release,CRE class,disclosed reset/maturity,delinquency,macro; accepted filing only; failed/merged banks retained
FORMULATION: DSCR_s=NOI_s/(I_s+A_s); I interest, A scheduled principal service; maturity balloon separately. Exposure-weight stress with missing bucket bounds.
BASELINE: CRE/assets and historic delinquency
CANDIDATE: interval stress features + logistic panel
ADVANCED: hierarchical competing-risk refinancing
EVAL: Brier, calibration, tail recall; missing maturities and failed banks
RISK: aggregate Call Reports lack loan terms/NOI; do not infer exact maturity
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
