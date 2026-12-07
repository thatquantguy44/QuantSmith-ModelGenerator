# SPEC — A09 — DvP Settlement Gridlock Cycle Feasibility
Status: proposed; US / European securities settlement.
## Decision and falsification
Cash and securities dependencies may form cycles that cannot settle individually despite feasible atomic multilateral execution where supported. H1: A permitted atomic-cycle scheduler lowers peak prefunded cash by 10% versus FIFO without increasing late obligations. H0: candidate fails the preregistered gate against credible baseline. ≥10% lower peak cash with zero additional missed deadlines or conservation violations
## Model
min_x max_t Σ_p prefund_p,t + λ Σ_e delay_e; x_e∈{0,1}; each participant cash/securities balances nonnegative before/after atomic batch, deadlines and platform atomicity required.
## Contract
obligation edge, cash USD, security ID, shares, deadlines, balances, platform capability, legal netting permission. At settlement decision use confirmed balances and currently accepted instructions; atomic cycles only when platform explicitly supports them. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including three-node cash cycle but one leg lacks securities; reject non-atomic platform.
REQ-02 implement baseline FIFO with cash prefunding; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement MILP cycle selection with cash and security conservation; AC-03 evaluate peak prefund, weighted lateness, throughput, invariant violations against gate ≥10% lower peak cash with zero additional missed deadlines or conservation violations.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Simulated 100–1000 legs; complexity limits and FIFO fallback; no live settlement. and sensitivity to Payment-system research cannot establish legal DvP batch support; no unilateral netting..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $160k (development, data and maintenance); launch after 8 months; annual operating benefit net of direct incremental execution costs $115k, assumed from $50m peak eligible cash × 23 bps annual net opportunity cost. Gross 24-month benefit $153.3k; net ROI -4.2% = (benefit−cost)/cost. At 50% benefit realization ROI -52.1%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $120.0k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Payment-system research cannot establish legal DvP batch support; no unilateral netting.
