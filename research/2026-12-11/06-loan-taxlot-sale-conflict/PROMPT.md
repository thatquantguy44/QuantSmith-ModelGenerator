# PROMPT — Lendable Tax-Lot Sale Conflict Allocator
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for US taxable institutional portfolios.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Joint lot selection reduces modeled tax-plus-delivery cost by 5% versus highest-basis selection while preserving mandate and settlement obligations.
DATA: account × lot × security: cost basis, holding period, on-loan quantity, availability, sale instruction, approved tax policy
CLOCK: At approved sale instruction; use only predecision lot and loan states; no future gains or final recall confirmation.
MATH: min_x Σ_l x_l[τ_l(P−b_l)+c_l]; x_l shares sold, b_l basis, P price, τ approved marginal tax factor, c expected delivery/recall cost per share; Σx=Q, 0≤x≤eligible lot shares.
BASELINE: Highest eligible basis lot first
CANDIDATE: Mixed-integer cost-aware lot selector
RISK: Wash-sale interaction, unobserved other accounts, fungible securities versus bookkeeping lot assignment; no automatic tax certification.
GATE: Net modeled cost, settlement misses, tax-rule violations; ≥5% reduction and zero seeded eligibility breaches.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
