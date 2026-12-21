# 05 — Securities-Lending Benchmark Self-Inclusion Bias

**A — Securities finance | US/EU equity lending | Priority 93/100 | Proposal only**

1. Source: - [Public foundation](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets) — Quarterly bulk postings of public fund holdings; not loan-level live exposure.
   - [Public foundation](https://developer.finra.org/docs) — Consolidated short interest dataset available by 4:40pm ET on publication date; not locate request history.
2. Freeze decision snapshot: Peer snapshots as originally disseminated, not revised constituents; exclude evaluated participant only when permitted. Validate security_id, date, fee, weight, approved peer cohort, coverage, own contribution, fee convention.
3. Register H1 Leave-one-participant-out benchmark cuts known self-inclusion bias by 50% on independently adjudicated aggregates and improves holdout fee attribution MAE by 10%. before holdout.
4. Baseline Published aggregate benchmark; then Leave-one-out matched peer estimator; challenger Partial-identification hierarchical benchmark with contributor uncertainty only on development set.
5. Evaluate Bias, MAE, coverage, uncertainty width, run Single contributor, unknown weights, cash rebate sign mismatch, compare same rights/feasibility and costs.
6. Report confidence intervals, failures, Illustrative only: 24-month all-in research/engineering/data/maintenance cost $120k; launch month 5; annual net operating benefit $100k, assumption 500 annual attribution investigations × $200 net saved effort. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +31.9%; 50% realization -34.0%; zero benefit −100%; break-even annual benefit $75.8k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
7. Reviewer approves further research or archives negative result. No automatic execution. BLOCKED for empirical validation: Licensed anonymized benchmark and composition metadata; Own approved contribution and benchmark contract rights. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.
