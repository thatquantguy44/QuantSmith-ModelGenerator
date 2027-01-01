# SPEC — FDI reinvested earnings versus cash-transfer proxy
B — Domestic/global quant | Global EM FX and sovereign credit | 18 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-18-01 decision and falsifiable hypothesis
Headline direct-investment flows include reinvested earnings that are not equivalent to cross-border cash transfers.
H1: 10% lower next-quarter tail pinball loss across country holdouts; exact component reconciliation. H0: not materially improved or unsafe.
## REQ-18-02 mathematical contract
F^{adj}=F^{DI}−RE^{DI} on identical sign, direction, period and scope; RE reinvestment component. Adjusted series still includes noncash items, not actual settlement. Fit Qτ(FX stress)=α+β Fadj/reserves+γX.
## REQ-18-03 data
country, BOP_component, directional_basis, sign, observed_period, release_ts, reserves, FX. After national or IMF publication, whichever source actually used; record revision vintages
## NFR-18-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-18-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-18-01 baseline and acceptance
Headline FDI and lagged FX risk → Vintage component bridge and quantile panel → Hierarchical latent cash-flow bounds with missing components. 10% lower next-quarter tail pinball loss across country holdouts; exact component reconciliation.
Risks: Mixing asset/liability and directional basis; revisions; survivor countries; cash-flow overclaim. Illustrative, undiscounted 24-month project ROI only: budget $120k (development/data/maintenance), annual net benefit $80k after direct execution friction, launch delay 6 months, driver $160m monitored exposure × 5 bp. ROI=(B*(24-d)/12-C)/C=0.0%; at 50% benefit -50.0%; zero benefit −100%; annual break-even $80.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
