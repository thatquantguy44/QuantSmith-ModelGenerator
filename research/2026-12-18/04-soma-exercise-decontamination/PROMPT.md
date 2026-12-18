# Parameterized research prompt — SOMA Small-Value Exercise Demand Decontamination
**QMG-20261218-04 | A — Securities finance | US Treasury lending | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, US Treasury lending
DECISION: Separate test exercises from ordinary auction scarcity features.
H1: Cut false scarcity alerts on exercises 20% and improve next-session pinball loss 5%.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: operation_id,CUSIP,submission,acceptance,availability,type,announcement and result time; version amended dates; abstain on unknown type
FORMULATION: s_it=Q_bid,ordinary/max(Q_available,ε); tag ordinary only if known by t, never infer from low volume. Forecast conditional qτ(s_i,t+1).
BASELINE: pool operations by date
CANDIDATE: tagged quantile forecast
ADVANCED: hierarchical censored-demand model
EVAL: alert false-positive, pinball loss, tag precision 98%; same-day dual auctions and reschedule
RISK: voluntary participants not whole market; public availability may be incomplete
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
