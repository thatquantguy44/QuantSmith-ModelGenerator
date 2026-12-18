# Parameterized research prompt — Collateral Security Maturity Coverage Cliff
**QMG-20261218-09 | A — Securities finance | US Treasury collateral | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, US Treasury collateral
DECISION: Preposition replacements for maturing pledged securities.
H1: Reduce peak coverage-shortfall ES 10% without larger carrying budget.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: CUSIP,maturity,coupon,lot,pledge,coverage,lead time; issue terms known before planning; no unsettled proceeds counted
FORMULATION: C_jt=Σ_i q_ijt v_it(1−h_ij)1{t<m_i}+K_jt; m redemption timestamp, K settled eligible cash; minimize carry and transfer cost with coverage/inventory constraints.
BASELINE: replace on maturity day
CANDIDATE: time-expanded LP ladder
ADVANCED: robust settlement lag and redemption cash scenarios
EVAL: shortfall ES, cost; holiday maturity and pending proceeds
RISK: public Treasury stock not pledged inventory; contract rights differ
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
