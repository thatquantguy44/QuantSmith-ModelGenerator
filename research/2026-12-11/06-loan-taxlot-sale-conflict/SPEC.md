# SPEC — Lendable Tax-Lot Sale Conflict Allocator
ID QMG-20261211-06; A — Securities finance; US taxable institutional portfolios; status draft.
## Decision and falsification
Selling an on-loan tax lot may impose recall or replacement friction absent from tax-lot selection.
H1: Joint lot selection reduces modeled tax-plus-delivery cost by 5% versus highest-basis selection while preserving mandate and settlement obligations.
H0: Highest eligible basis lot first is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
min_x Σ_l x_l[τ_l(P−b_l)+c_l]; x_l shares sold, b_l basis, P price, τ approved marginal tax factor, c expected delivery/recall cost per share; Σx=Q, 0≤x≤eligible lot shares.
## Inputs and clocks
account × lot × security: cost basis, holding period, on-loan quantity, availability, sale instruction, approved tax policy. At approved sale instruction; use only predecision lot and loan states; no future gains or final recall confirmation. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Highest eligible basis lot first; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Mixed-integer cost-aware lot selector; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Net modeled cost, settlement misses, tax-rule violations; ≥5% reduction and zero seeded eligibility breaches.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Wash-sale interaction, unobserved other accounts, fungible securities versus bookkeeping lot assignment; no automatic tax certification.
## Economics
Illustrative only: total 24-month project cost $135k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $110k after 6 months. Lever: 2,000 eligible sales × $55 net avoided costs = $110k/year. Base ROI 22.2%, 50% benefit ROI -38.9%, zero benefit −100%; break-even annual benefit $90.0k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.
