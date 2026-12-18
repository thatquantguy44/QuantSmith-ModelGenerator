# Parameterized research prompt — Stock Compensation Net Dilution versus Buyback Offset
**QMG-20261218-11 | B — Domestic/global quantitative research | US equities | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, US equities
DECISION: Distinguish genuine net share shrinkage from employee issuance.
H1: Improve next-year share growth MAE 10% over buyback yield and lagged growth.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: issuer,accession,period,end shares,repurchased shares,award settlement,split factor; accepted filing before next-session decision, preserve restatements
FORMULATION: ΔS=I_emp+I_other−R+X; split-adjusted shares, I issuance, R shares repurchased, X documented adjustments/residual. Diluted weighted-average shares separate.
BASELINE: buyback yield and lagged share growth
CANDIDATE: accession-aware share bridge + panel regression
ADVANCED: interval issuance residual and delisted-issuer panel
EVAL: MAE, residual, evidence precision 98%; split and treasury retirement
RISK: SBC expense not shares; weighted-average versus endpoint distinction
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
