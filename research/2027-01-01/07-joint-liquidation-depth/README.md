# README — Shared collateral liquidation depth budget
A — Securities finance | US corporate bond repo | 07 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: A — Securities finance; US corporate bond repo; score 88/100.

Problem/decision: Independent counterparty closeout estimates can double count available market depth during common stress.

Hypothesis/go threshold: 10% lower stressed closeout loss forecast MAE with zero aggregate depth violations. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: min_{q_it} Σ_i,t (spread_i q_it+η_i q_it²/D_it)+Σ_i penalty_i residual_i; q sales in scenario, D executable depth, Σ_counterparty q_it≤D_it, residual inventory conservation and approved liquidation windows.

Baseline: Independent per-netting-set liquidation haircut. Candidate: Joint convex liquidation optimizer. Advanced: Distributionally robust correlated default and market-depth stress.

Input contract: scenario_id, bond_id, depth_bucket, holdings_by_netting_set, liquidation_deadline, spread, recovery. Timing: Stress decision before scenario; realized trades only labels; no sharing private records. Leakage/survivorship risks: Survivorship of liquid issues; double-counting dealer quotes; unrealizable fills.

1. Public first: FINRA TRACE public trade context and securities financing liquidity literature; trades not quotes. Verified source pages (not datasets downloaded):
- https://syndication.finra.org/content/what-trace-and-how-can-it-help-me
- https://doi.org/10.1093/rof/rfae033
2. Licensed: licensed executable bond depth/quotes. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned synthetic or approved aggregate collateral closeout quantities. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $165k (development/data/maintenance), annual net benefit $85k after direct execution friction, launch delay 8 months, driver $425m stressed monitored exposure × 2 bp assumed annual value. ROI=(B*(24-d)/12-C)/C=-31.3%; at 50% benefit -65.7%; zero benefit −100%; annual break-even $123.8k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: High difficulty; risk scenario engine only. Publication contribution: Endogenous market-depth scarcity under simultaneous liquidations. Novelty screen: Extends closeout valuation dispersion to shared competing liquidation capacity; not independent WWR.

