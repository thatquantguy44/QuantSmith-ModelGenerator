---
name: loan-spinoff-entitlement
description: "Spin-Off Loan Multi-Asset Entitlement Ledger research workflow for US equities"
---
# Reusable research skill
**QMG-20261218-01 | A — Securities finance | US equities | draft design, not implemented**

Trigger: Resolve parent, child and fractional cash obligations without treating unsettled claims as inventory.

1. Read SPEC and source rights; reconstruct loan_id,event_id,asset,record date,ratio,settlement IDs; use accepted announcement versions known by decision, never final fractional price before release at decision time.
2. Build synthetic positive and negative fixtures, including unexplained quantity per asset and cost; revised ratio, fraction, duplicate settlement fixtures.
3. Run/verify baseline parent-only quantity reconciliation before candidate rational arithmetic multi-asset ledger; compare advanced SMT-verified obligation DAG only if warranted.
4. Freeze splits and costs, test hypothesis: Catch every seeded omission/duplicate and cut verified exception costs 20%.
5. Stress custodian distribution need not equal contractual borrower obligation; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
