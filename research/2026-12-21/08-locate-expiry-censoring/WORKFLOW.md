# 08 — Locate Request Expiry Censoring and Latent Demand Lifetime

**A — Securities finance | US stock loan | Priority 90/100 | Proposal only**

1. Source: - [Public foundation](https://developer.finra.org/docs) — Consolidated short interest dataset available by 4:40pm ET on publication date; not locate request history.
2. Freeze decision snapshot: Feature cutoff at request arrival or decision; subsequent reopen and cancellation are labels, not predictors. Validate request_id, open_at, explicit_cancel_at, fill_at, administrative_expiry_at, followup_label, requested_qty.
3. Register H1 Competing-risk model reduces 60-minute active-demand Brier score by 10% versus expiry-as-cancel, verified against independent follow-up labels. before holdout.
4. Baseline Treat expiry as cancellation; then Competing-risk survival with censored requests; challenger Joint informative censoring model with partial identification only on development set.
5. Evaluate Integrated Brier, calibration, cost-weighted reservation error, run Expiry followed by fill, duplicate request, informative expiry, compare same rights/feasibility and costs.
6. Report confidence intervals, failures, Illustrative only: 24-month all-in research/engineering/data/maintenance cost $130k; launch month 6; annual net operating benefit $100k, assumption 2,000 avoidable misreservations × $50 net annual value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +15.4%; 50% realization -42.3%; zero benefit −100%; break-even annual benefit $86.7k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
7. Reviewer approves further research or archives negative result. No automatic execution. BLOCKED for empirical validation: Market borrow supply/fee history if licensed; Approved anonymized request lifecycles and independently labeled followups. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.
