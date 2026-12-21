---
name: treasury-auction-allotment
description: Research treasury auction allotment with point-in-time evidence and falsification.
---

# 19 — Treasury Auction Bidder-Allotment Surprise and Curve Hedge

**B — Domestic/global quant | US rates | Priority 89/100 | Proposal only**

Trigger when analyst requests Treasury Auction Bidder-Allotment Surprise and Curve Hedge. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate auction_id, tenor, offering, competitive category accepted amounts, result time, when-issued price, curve quotes against schema and clock: At official result dissemination; when-issued reference quote strictly pre-result; execute only next feasible quote. (2) Compute Let w_k=A_k/sum_j A_j for mutually exclusive competitive allotments; z=w-E_train[w|tenor,size,calendar]; regress delta y_hedged=beta'z+gamma tail+epsilon. Enforce sum w=1, hedge weights satisfy DV01 neutrality and position bounds. Bidder categories are not investor nationality. (3) compare Tail, bid-to-cover and lagged curve and Composition residual ridge/local projection, challenger Compositional log-ratio hierarchical panel with regime changes. (4) Run Noncompetitive included in denominator, classification changes, result timestamp leak; assess RMSE, tail risk, transaction-cost-adjusted hedge error. (5) Report evidence, constraints, scenario economics and go/no-go: Composition surprise improves next-session duration-neutral curve shock RMSE by 10% over auction tail and bid-to-cover alone. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).
