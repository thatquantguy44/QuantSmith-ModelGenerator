# Parameterized research prompt — Pre-Match Settlement Exception Intervention Value
**QMG-20261218-08 | A — Securities finance | US/EU settlements | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, US/EU settlements
DECISION: Prioritize unmatched instruction reviews by incremental preventable loss.
H1: Improve timely resolutions per analyst hour 10% without missing mandatory cases.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: instruction,status,reason,arrival,cutoff,action,duration,outcome; freeze at triage; randomize eligible review or log propensities
FORMULATION: max Σ_i x_i(τ_i L_i−c_i), Σ_i x_i t_i≤T; τ incremental resolution probability, L avoidable loss, c cost, t minutes, T staff budget; mandatory x=1.
BASELINE: oldest unmatched first
CANDIDATE: randomized cost-weighted intervention study
ADVANCED: doubly robust uplift + assignment
EVAL: timely resolutions/hour, net cost; randomized holdout; mandatory and fairness fixtures
RISK: selection bias; CTM source does not establish SFT coverage
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
