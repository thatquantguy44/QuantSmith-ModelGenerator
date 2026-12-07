# SPEC — A06 — Treasury Cash–Futures Cross-Margin Offset Decay
Status: proposed; US eligible CME–FICC accounts.
## Decision and falsification
Margin offsets can change as futures roll, basis widens or hedge DV01 drifts; today's margin saving can vanish under stress. H1: Stress-aware offset monitoring reduces projected peak collateral shortfall by 10% versus fixed offset percentages at equal hedge exposure. H0: candidate fails the preregistered gate against credible baseline. ≥10% lower peak shortfall ES with same DV01 tolerance and no eligibility violation
## Model
ΔIM_s=IMcash_s+IMfut_s−IMjoint_s in USD; choose hedge h to min E[funding(IMjoint)]+λ ES95(shortfall); |DV01cash+h DV01fut|≤ε, approved accounts/limits only.
## Contract
positions, DV01, contract expiry, margin estimates by scenario, eligible account/version, liquidity buffers. Only published method and authorized calculator snapshots available at decision; stress before roll, not hindsight parameters. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including roll into new contract with different duration and offset revoked.
REQ-02 implement baseline Static offset haircut and DV01 hedge; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Scenario offset decay surface and constrained hedge; AC-03 evaluate peak shortfall ES, margin prediction error, residual DV01 against gate ≥10% lower peak shortfall ES with same DV01 tolerance and no eligibility violation.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Read-only shadow estimator; model risk and member access gate; include roll spreads. and sensitivity to Actual CCP algorithms/account approvals are not public; estimates cannot certify margin..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $175k (development, data and maintenance); launch after 8 months; annual operating benefit net of direct incremental execution costs $130k, assumed from $100m eligible liquidity buffer × 13 bps annual net funding saving. Gross 24-month benefit $173.3k; net ROI -1.0% = (benefit−cost)/cost. At 50% benefit realization ROI -50.5%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $131.3k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Actual CCP algorithms/account approvals are not public; estimates cannot certify margin.
