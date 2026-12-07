# PROMPT — B20 — US Corporate Defined-Benefit Pension Discount-Rate Exposure
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for US listed corporates / credit and equity.
HYPOTHESIS: Disclosure-derived liability duration and asset allocation improve next-year contribution-risk MAE by 10% over funded status alone.
MODEL: ΔL≈−D_L L Δy+0.5 C_L L Δy²; ΔA=Σ_k A_k r_k; deficit=max(L+ΔL−A−ΔA,0); L,A USD, D years, C year²; constrain scenarios to disclosed plan and distinguish economic from accounting contributions.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: as-filed pension note assets/liabilities, discount rate, sensitivities, planned contributions, asset mix, yield/returns
TIME RULE: At filing accession; do not use later amended note; current yield scenario not realized future cash flow; holdout next annual contribution.
BASELINE: Funded ratio and trailing contributions
CANDIDATE: Disclosure-based duration/asset stress and panel forecast
METRICS: contribution MAE USD scaled by assets, stress ranking, extraction accuracy
NEGATIVE CASE: multiple plans, negative funded status, duration absent, non-US plan mix
GATE: ≥10% lower MAE and ≥98% verified numeric field precision; separate contributions from accounting expense
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.
