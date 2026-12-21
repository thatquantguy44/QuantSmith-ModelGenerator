# 02 — Collateral Concentration Denominator-Cliff Stress

**A — Securities finance | US/EU collateralized financing | Priority 96/100 | Proposal only**

1. Source: - [Public foundation](https://dtcclearning.com/products-and-services/fixed-income-clearing/clearing-fund-management-cfm.html) — FICC deposit/withdrawal/substitution interface is documented; member records are not public.
   - [Public foundation](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets) — Quarterly bulk postings of public fund holdings; not loan-level live exposure.
2. Freeze decision snapshot: Recompute after confirmed valuations or approved withdrawals; scenario shocks frozen before validation. Validate lot_id, issuer_id, valuation_basis, price, haircut, concentration_cap, scenario_id, withdrawal_status.
3. Register H1 Reduce stressed concentration breaches by 15% at equal initial coverage and no higher carrying cost than a 2% tolerance. before holdout.
4. Baseline Static percentage cap check; then Scenario ratio stress and buffer optimizer; challenger Distributionally robust fractional constraints with joint withdrawals only on development set.
5. Evaluate Stress breaches, buffer cost, coverage violations, run Unrelated asset shock, zero denominator, haircut basis mismatch, compare same rights/feasibility and costs.
6. Report confidence intervals, failures, Illustrative only: 24-month all-in research/engineering/data/maintenance cost $125k; launch month 5; annual net operating benefit $120k, assumption $600m eligible collateral × 2 bp annual net avoided replacement cost. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +52.0%; 50% realization -24.0%; zero benefit −100%; break-even annual benefit $78.9k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
7. Reviewer approves further research or archives negative result. No automatic execution. BLOCKED for empirical validation: Approved price and issuer master; Collateral holdings, legal cap definitions and withdrawal events. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.
