---
name: repo-excoupon-coverage
description: "Repo Ex-Coupon Collateral Coverage Discontinuity research workflow for US/UK bonds"
---
# Reusable research skill
**QMG-20261218-02 | A — Securities finance | US/UK bonds | draft design, not implemented**

Trigger: Separate coupon detachment valuation changes from genuine margin deficits.

1. Read SPEC and source rights; reconstruct bond, coupon schedule, price convention, ex-date, receivable status, haircut; as-of approved terms and marks before margin run at decision time.
2. Build synthetic positive and negative fixtures, including false alerts, missed deficits and cent reconciliation; negative AI where allowed and double count fixtures.
3. Run/verify baseline clean price or stale dirty mark before candidate coupon-state coverage ledger; compare advanced scenario bounds for delayed coupon receipts only if warranted.
4. Freeze splits and costs, test hypothesis: Reduce false margin alerts 25% with zero seeded missed coverage deficits.
5. Stress coupon receipt/ownership and ex-date conventions differ; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
