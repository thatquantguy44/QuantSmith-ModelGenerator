# Parameterized research prompt — Margin Minimum Transfer Amount Residual Risk
**QMG-20261218-06 | A — Securities finance | US/EU bilateral SFT | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, US/EU bilateral SFT
DECISION: Manage approved call timing under thresholds and rounding.
H1: Reduce margin processing expense 10% without increased tail uncovered exposure.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: agreement,threshold,MTA,rounding,marks,call and settlement timestamps; approved version only, pending call not settled
FORMULATION: m_t=Round_l(G_t)1{|Round_l(G_t)|≥M}; G contractual signed gap, l rounding increment, M minimum transfer; ES95(max(G−settled_m,0))≤ approved risk budget. Mandatory calls forced.
BASELINE: call whenever eligible threshold reached
CANDIDATE: discrete-event residual ledger
ADVANCED: constrained MDP with settlement lag
EVAL: cost, uncovered ES, reconciliation; threshold equality, negative return, rounding to zero
RISK: contract rules differ; no discretionary delay of required calls
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
