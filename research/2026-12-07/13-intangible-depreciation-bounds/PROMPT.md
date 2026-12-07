# PROMPT — B13 — US Intangible Capital Depreciation Identification Bounds
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for US equities.
HYPOTHESIS: A range of plausible industry-specific depreciation rates yields more stable net-of-cost value rankings and improves holdout ROIC forecast MAE by 5% versus fixed depreciation.
MODEL: K_i,t(δ)=(1−δ_s)K_i,t−1+R&D_i,t, δ_s∈[δlow_s,δhigh_s]; adjusted book B*=B+K minus already capitalized amount; rank intervals across δ; abstain if sign flips; no double count.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: as-filed R&D, capitalized software/intangibles, book equity, industry, delistings, return/ROIC outcomes
TIME RULE: At EDGAR accession availability; annual/quarterly units align; estimates trained only past data; preserve missing R&D as missing.
BASELINE: Standard book-to-market and fixed-depreciation intangible factor
CANDIDATE: Partial-identification rank intervals and abstention
METRICS: ROIC MAE, rank stability, coverage, net turnover-adjusted return
NEGATIVE CASE: R&D omitted versus zero; acquired intangible double count; delisted company
GATE: ≥5% ROIC MAE improvement vs fixed model, rank coverage ≥60%; net return reported not assumed
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.
