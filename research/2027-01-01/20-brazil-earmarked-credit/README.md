# README — Brazil earmarked credit and bank monetary pass-through
B — Domestic/global quant | Brazil bank equities and rates | 20 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: B — Domestic/global quant; Brazil bank equities and rates; score 91/100.

Problem/decision: Regulated or earmarked loans may reprice differently from market-priced credit; aggregate loan rate obscures margin sensitivity.

Hypothesis/go threshold: 10% lower next-quarter bank NII MAE; stable out-of-bank and policy-regime holdouts. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: ΔNII_i≈Σ_k A_ik β_k ΔSelic Δ−Σ_l L_il γ_l ΔSelic Δ; A/L comparable asset/liability balances, β/γ pass-through estimated only on past releases, Δ horizon year fraction; isolate origination mix from outstanding book repricing.

Baseline: Single bank-wide policy-rate beta. Candidate: Segmented distributed lag with fixed exposure weights. Advanced: Hierarchical state-space repricing and policy endogeneity controls.

Input contract: bank_id, credit_type, outstanding_balance, origination_rate, liability_mix, release_ts, NII. Timing: At actual BCB data and issuer disclosure release; never use future Selic decisions. Leakage/survivorship risks: Origination rate not portfolio yield; composition effects; missing exited banks.

1. Public first: BCB earmarked new-credit rate series is value-weighted; bank book breakdown separately needed. Verified source pages (not datasets downloaded):
- https://opendata.bcb.gov.br/pt_BR/dataset/20756-average-interest-rate-of-earmarked-new-credit-operations---total
2. Licensed: licensed bank fundamentals, prices and curves. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned analyst mapping of credit type and liabilities. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $125k (development/data/maintenance), annual net benefit $100k after direct execution friction, launch delay 6 months, driver $200m monitored bank exposure × 5 bp. ROI=(B*(24-d)/12-C)/C=20.0%; at 50% benefit -40.0%; zero benefit −100%; annual break-even $83.3k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium-high difficulty; monitor conditional on exposure data. Publication contribution: Directed credit and heterogeneous monetary transmission. Novelty screen: Different from Pix fee substitution and general deposit beta: directed-credit asset repricing.

