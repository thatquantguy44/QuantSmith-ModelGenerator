# SKILL — Amortizing agency MBS loan fee base
A — Securities finance | US agency MBS securities lending | 05 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: factor-fee-research
description: Research Amortizing agency MBS loan fee base with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: Fannie Mae PoolTalk documents current and historical pool factors.
2. Freeze pool_id, original_face, factor_version, published_at, effective_date, quote_basis, fee, accrual_basis; At daily billing estimate use approved known factor; later corrections separately versioned.
3. Manually solve one synthetic example using Fee=Σ_d q_original F_{v(d)} P_d/100 × f_d Δ_d; F authorized pool factor, P price per 100 current par, f annual fee, Δ day count; alternative face-value terms explicit; no double factor or retroactive use absent authorization.; include zero/missing and boundary cases.
4. Fit/replay Static original face fee base, then Decimal factor-vintage accrual ledger; compare at identical capacity and friction.
5. Attack Latest factor backfill; price already factor adjusted; missing zero-balance pools; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 100% seeded convention errors caught and ≥25% lower adjudicated absolute fee error; cent-level reconciliation.
