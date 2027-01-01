# README — Amortizing agency MBS loan fee base
A — Securities finance | US agency MBS securities lending | 05 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: A — Securities finance; US agency MBS securities lending; score 96/100.

Problem/decision: Avoid persistent loan-fee errors when face value amortizes; factor publication and contractual effective date differ.

Hypothesis/go threshold: 100% seeded convention errors caught and ≥25% lower adjudicated absolute fee error; cent-level reconciliation. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: Fee=Σ_d q_original F_{v(d)} P_d/100 × f_d Δ_d; F authorized pool factor, P price per 100 current par, f annual fee, Δ day count; alternative face-value terms explicit; no double factor or retroactive use absent authorization.

Baseline: Static original face fee base. Candidate: Decimal factor-vintage accrual ledger. Advanced: Independent cashflow replay with factor-correction reconciliation.

Input contract: pool_id, original_face, factor_version, published_at, effective_date, quote_basis, fee, accrual_basis. Timing: At daily billing estimate use approved known factor; later corrections separately versioned. Leakage/survivorship risks: Latest factor backfill; price already factor adjusted; missing zero-balance pools.

1. Public first: Fannie Mae PoolTalk documents current and historical pool factors. Verified source pages (not datasets downloaded):
- https://capitalmarkets.fanniemae.com/mortgage-backed-securities/mbs-contact-information
2. Licensed: licensed current-par prices and bond master. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned loan fee terms and actual billing adjustments. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $100k (development/data/maintenance), annual net benefit $120k after direct execution friction, launch delay 4 months, driver 800 avoided adjustments × $150. ROI=(B*(24-d)/12-C)/C=100.0%; at 50% benefit 0.0%; zero benefit −100%; annual break-even $60.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; high synthetic prototype feasibility. Publication contribution: Temporal financial measurement and amortizing loan revenue. Novelty screen: Prior MBS factor shock concerns margin; this concerns amortizing loan fee base and billing.

