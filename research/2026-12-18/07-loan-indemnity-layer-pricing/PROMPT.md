# Parameterized research prompt — Securities Loan Indemnity Deductible Attachment
**QMG-20261218-07 | A — Securities finance | US agency lending | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, US agency lending
DECISION: Estimate contract-specific contingent indemnity layers.
H1: Improve stress-cost MAE 10% over proportional allocation and reproduce fixture payouts exactly.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: coverage ID, exclusions, limits, loss definition, collateral closeout; known approved scope before quote; realized loss labels later
FORMULATION: P_s=min(L,max(0,X_s−D)); X covered loss, D deductible, L limit; expected payout Σp_s P_s plus capital/expense. Exclusions applied first.
BASELINE: proportional notional cost
CANDIDATE: payout waterfall Monte Carlo
ADVANCED: robust tail allocation with sparse-loss bounds
EVAL: payout exactness, stress MAE; exclusions and exhausted aggregate limit
RISK: deductibles are hypothetical contract terms, not universal market features
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
