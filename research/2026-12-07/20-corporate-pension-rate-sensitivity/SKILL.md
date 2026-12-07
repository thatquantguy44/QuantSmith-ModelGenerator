---
name: corporate-pension-rate-sensitivity
description: "Research US Corporate Defined-Benefit Pension Discount-Rate Exposure with point-in-time evidence and falsifiable evaluation."
---
# Skill — B20 — US Corporate Defined-Benefit Pension Discount-Rate Exposure
Trigger: Corporate pension funded-status changes can affect contributions, leverage and future cash flows independently of operating earnings.
Prerequisites: source rights, decision clock, approved constraints and schema (as-filed pension note assets/liabilities, discount rate, sensitivities, planned contributions, asset mix, yield/returns).
1. Verify At filing accession; do not use later amended note; current yield scenario not realized future cash flow; holdout next annual contribution. and archive source/vintage.
2. Generate multiple plans, negative funded status, duration absent, non-US plan mix; record expected negative outcome.
3. Build Funded ratio and trailing contributions with matched costs; implement Disclosure-based duration/asset stress and panel forecast only after baseline gate.
4. Evaluate contribution MAE USD scaled by assets, stress ranking, extraction accuracy; stress Discount-rate sensitivity disclosure incomplete; funding regulation and sponsor discretion confound.; compare Hierarchical plan-level duration inference and stochastic cash-flow policy only if justified.
5. Stop if ≥10% lower MAE and ≥98% verified numeric field precision; separate contributions from accounting expense is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.
