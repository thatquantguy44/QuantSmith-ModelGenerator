# Parameterized research prompt — Repo Ex-Coupon Collateral Coverage Discontinuity
**QMG-20261218-02 | A — Securities finance | US/UK bonds | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, US/UK bonds
DECISION: Separate coupon detachment valuation changes from genuine margin deficits.
H1: Reduce false margin alerts 25% with zero seeded missed coverage deficits.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: bond, coupon schedule, price convention, ex-date, receivable status, haircut; as-of approved terms and marks before margin run
FORMULATION: G=R−[Σ_i q_i(P_i+AI_i)(1−h_i)/100+E]; R required coverage, q face, P clean price, AI accrued per 100, h haircut, E explicitly eligible receivable; otherwise E=0.
BASELINE: clean price or stale dirty mark
CANDIDATE: coupon-state coverage ledger
ADVANCED: scenario bounds for delayed coupon receipts
EVAL: false alerts, missed deficits and cent reconciliation; negative AI where allowed and double count fixtures
RISK: coupon receipt/ownership and ex-date conventions differ
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
