# SPEC — A04 — Cash Equity versus Total-Return Swap Financing Frontier
Status: proposed; US and UK institutional equity financing.
## Decision and falsification
Physical and synthetic long exposures differ in financing spread, margin, dividends and counterparty limits. H1: A matched cash/TRS cost frontier reduces realized all-in holding cost by 5% for legally comparable exposures. H0: candidate fails the preregistered gate against credible baseline. ≥5% cost reduction at matched exposure; no worse stress ES or eligibility breaches
## Model
min_x Σ_j x_j(carry_j+margin_cost_j+tax_j+execution_j)+λ ES95(L(x)); x_j USD exposure allocation; Σ x_j=N, 0≤x_j≤eligible capacity_j, matched delta/dividend exposure and approved counterparties.
## Contract
spot quotes, swap financing spread, dividend terms, reset dates, initial/variation margin, legal/tax treatment. Use executable quotes before decision; terms effective and received at t; never use realized dividends as expectations. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including swap quote indicative only; dividend adjustment differs; fail closed.
REQ-02 implement baseline Physical cash financing benchmark under same exposure; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Constrained scenario cost frontier; AC-03 evaluate net annualized cost bps, hedge error, margin ES, feasible capacity against gate ≥5% cost reduction at matched exposure; no worse stress ES or eligibility breaches.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Limit pilot to authorized matched products; include unwind and collateral funding; no live trading. and sensitivity to Public swap prints omit negotiated economics; tax/legal equivalence not assumed..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $180k (development, data and maintenance); launch after 8 months; annual operating benefit net of direct incremental execution costs $150k, assumed from $300m equivalent exposure × 5 bps annual net savings. Gross 24-month benefit $200.0k; net ROI +11.1% = (benefit−cost)/cost. At 50% benefit realization ROI -44.4%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $135.0k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Public swap prints omit negotiated economics; tax/legal equivalence not assumed.
