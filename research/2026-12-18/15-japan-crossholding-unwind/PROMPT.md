# Parameterized research prompt — Japanese Cross-Shareholding Unwind and Free-Float Supply
**QMG-20261218-15 | B — Domestic/global quantitative research | Japan equities | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, Japan equities
DECISION: Separate announced strategic stake reductions from realized float changes.
H1: Improve next-quarter turnover MAE 10% beyond announcements, ≥98% verified edge precision.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: issuer,holder,report,share count,classification,release,split; freeze ownership and listing universe at decision
FORMULATION: U_i=Σ_j max(0,H_ji,t−1−H_ji,t)/Float_i,t−1; H split-adjusted strategic stake, only verified disposals, ambiguous changes interval-valued.
BASELINE: lagged turnover + announcement flag
CANDIDATE: bitemporal ownership graph panel
ADVANCED: matched staggered event analysis with pretrends
EVAL: MAE, edge precision; merger/split/placebo
RISK: transfer/reclassification not necessarily sale
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
