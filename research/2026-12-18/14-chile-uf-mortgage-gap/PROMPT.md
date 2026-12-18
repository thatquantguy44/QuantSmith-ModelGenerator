# Parameterized research prompt — Chile UF Mortgage Indexation Asset-Liability Gap
**QMG-20261218-14 | B — Domestic/global quantitative research | Chile bank credit and CLP rates | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, Chile bank credit and CLP rates
DECISION: Separate indexed mortgage exposures and UF funding mismatch from nominal rates.
H1: Improve next-quarter bank NII MAE 10% over nominal-rate model.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: bank,quarter,UF asset/liability,announced daily path,NII,curve; use monthly schedule only after publication and filing as-of
FORMULATION: G=A_UF−L_UF; ΔV_index≈G ΔUF/UF, A,L CLP-equivalent indexed balances. Separate principal accretion, fair value and coupon income; not NII identity.
BASELINE: nominal rates and loan growth
CANDIDATE: indexation-aware distributed lag
ADVANCED: partial identification with derivatives bounds
EVAL: NII MAE and stress calibration; unpublished UF schedule test
RISK: hedges, repricing and accounting detail may be missing
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
