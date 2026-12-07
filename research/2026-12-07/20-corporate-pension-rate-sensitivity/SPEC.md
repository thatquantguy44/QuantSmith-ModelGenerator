# SPEC — B20 — US Corporate Defined-Benefit Pension Discount-Rate Exposure
Status: proposed; US listed corporates / credit and equity.
## Decision and falsification
Corporate pension funded-status changes can affect contributions, leverage and future cash flows independently of operating earnings. H1: Disclosure-derived liability duration and asset allocation improve next-year contribution-risk MAE by 10% over funded status alone. H0: candidate fails the preregistered gate against credible baseline. ≥10% lower MAE and ≥98% verified numeric field precision; separate contributions from accounting expense
## Model
ΔL≈−D_L L Δy+0.5 C_L L Δy²; ΔA=Σ_k A_k r_k; deficit=max(L+ΔL−A−ΔA,0); L,A USD, D years, C year²; constrain scenarios to disclosed plan and distinguish economic from accounting contributions.
## Contract
as-filed pension note assets/liabilities, discount rate, sensitivities, planned contributions, asset mix, yield/returns. At filing accession; do not use later amended note; current yield scenario not realized future cash flow; holdout next annual contribution. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including multiple plans, negative funded status, duration absent, non-US plan mix.
REQ-02 implement baseline Funded ratio and trailing contributions; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Disclosure-based duration/asset stress and panel forecast; AC-03 evaluate contribution MAE USD scaled by assets, stress ranking, extraction accuracy against gate ≥10% lower MAE and ≥98% verified numeric field precision; separate contributions from accounting expense.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Annual risk research first; public accounting not position-level hedge; no trading assumed. and sensitivity to Discount-rate sensitivity disclosure incomplete; funding regulation and sponsor discretion confound..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $115k (development, data and maintenance); launch after 5 months; annual operating benefit net of direct incremental execution costs $95k, assumed from 500 analyst hours × $150 plus $20k annual avoided model rework. Gross 24-month benefit $150.4k; net ROI +30.8% = (benefit−cost)/cost. At 50% benefit realization ROI -34.6%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $72.6k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Discount-rate sensitivity disclosure incomplete; funding regulation and sponsor discretion confound.
