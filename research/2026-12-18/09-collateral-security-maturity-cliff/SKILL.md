---
name: collateral-security-maturity-cliff
description: "Collateral Security Maturity Coverage Cliff research workflow for US Treasury collateral"
---
# Reusable research skill
**QMG-20261218-09 | A — Securities finance | US Treasury collateral | draft design, not implemented**

Trigger: Preposition replacements for maturing pledged securities.

1. Read SPEC and source rights; reconstruct CUSIP,maturity,coupon,lot,pledge,coverage,lead time; issue terms known before planning; no unsettled proceeds counted at decision time.
2. Build synthetic positive and negative fixtures, including shortfall ES, cost; holiday maturity and pending proceeds.
3. Run/verify baseline replace on maturity day before candidate time-expanded LP ladder; compare advanced robust settlement lag and redemption cash scenarios only if warranted.
4. Freeze splits and costs, test hypothesis: Reduce peak coverage-shortfall ES 10% without larger carrying budget.
5. Stress public Treasury stock not pledged inventory; contract rights differ; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
