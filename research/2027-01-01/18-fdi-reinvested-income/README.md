# README — FDI reinvested earnings versus cash-transfer proxy
B — Domestic/global quant | Global EM FX and sovereign credit | 18 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: B — Domestic/global quant; Global EM FX and sovereign credit; score 89/100.

Problem/decision: Headline direct-investment flows include reinvested earnings that are not equivalent to cross-border cash transfers.

Hypothesis/go threshold: 10% lower next-quarter tail pinball loss across country holdouts; exact component reconciliation. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: F^{adj}=F^{DI}−RE^{DI} on identical sign, direction, period and scope; RE reinvestment component. Adjusted series still includes noncash items, not actual settlement. Fit Qτ(FX stress)=α+β Fadj/reserves+γX.

Baseline: Headline FDI and lagged FX risk. Candidate: Vintage component bridge and quantile panel. Advanced: Hierarchical latent cash-flow bounds with missing components.

Input contract: country, BOP_component, directional_basis, sign, observed_period, release_ts, reserves, FX. Timing: After national or IMF publication, whichever source actually used; record revision vintages. Leakage/survivorship risks: Mixing asset/liability and directional basis; revisions; survivor countries; cash-flow overclaim.

1. Public first: IMF BOP dataset contains financial and primary-income accounts; component coverage must be checked. Verified source pages (not datasets downloaded):
- https://data.imf.org/Datasets/BOP
2. Licensed: licensed FX and sovereign spread history. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned analyst country exposure mapping optional. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $120k (development/data/maintenance), annual net benefit $80k after direct execution friction, launch delay 6 months, driver $160m monitored exposure × 5 bp. ROI=(B*(24-d)/12-C)/C=0.0%; at 50% benefit -50.0%; zero benefit −100%; annual break-even $80.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium-high difficulty; public structural monitor possible. Publication contribution: International accounts measurement and monetary pressure. Novelty screen: Different from bilateral portfolio valuation residual: imputed direct-investment reinvestment.

