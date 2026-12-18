# Parameterized research prompt — Spin-Off Loan Multi-Asset Entitlement Ledger
**QMG-20261218-01 | A — Securities finance | US equities | draft design, not implemented**

```text
ROLE: skeptical quantitative analyst, US equities
DECISION: Resolve parent, child and fractional cash obligations without treating unsettled claims as inventory.
H1: Catch every seeded omission/duplicate and cut verified exception costs 20%.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}
TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}
COST={{COST_AND_CAPACITY}}; LIMITS={{APPROVED_CONSTRAINTS}}
DATA: loan_id,event_id,asset,record date,ratio,settlement IDs; use accepted announcement versions known by decision, never final fractional price before release
FORMULATION: e_j=q a_j−d_j; q eligible loan shares, a_j approved entitlement per share in asset j, d_j settled delivery. Unpaid quantities nonnegative except approved reversals; cash-in-lieu separate.
BASELINE: parent-only quantity reconciliation
CANDIDATE: rational arithmetic multi-asset ledger
ADVANCED: SMT-verified obligation DAG
EVAL: unexplained quantity per asset and cost; revised ratio, fraction, duplicate settlement fixtures
RISK: custodian distribution need not equal contractual borrower obligation
Return evidence spans with release times, hypotheses vs facts, reproducible metrics only if computed, uncertainty, and stop/go. If unavailable return BLOCKED. No live orders or restricted data.
```
