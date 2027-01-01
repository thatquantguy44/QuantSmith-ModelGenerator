# SPEC — Brazil earmarked credit and bank monetary pass-through
B — Domestic/global quant | Brazil bank equities and rates | 20 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-20-01 decision and falsifiable hypothesis
Regulated or earmarked loans may reprice differently from market-priced credit; aggregate loan rate obscures margin sensitivity.
H1: 10% lower next-quarter bank NII MAE; stable out-of-bank and policy-regime holdouts. H0: not materially improved or unsafe.
## REQ-20-02 mathematical contract
ΔNII_i≈Σ_k A_ik β_k ΔSelic Δ−Σ_l L_il γ_l ΔSelic Δ; A/L comparable asset/liability balances, β/γ pass-through estimated only on past releases, Δ horizon year fraction; isolate origination mix from outstanding book repricing.
## REQ-20-03 data
bank_id, credit_type, outstanding_balance, origination_rate, liability_mix, release_ts, NII. At actual BCB data and issuer disclosure release; never use future Selic decisions
## NFR-20-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-20-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-20-01 baseline and acceptance
Single bank-wide policy-rate beta → Segmented distributed lag with fixed exposure weights → Hierarchical state-space repricing and policy endogeneity controls. 10% lower next-quarter bank NII MAE; stable out-of-bank and policy-regime holdouts.
Risks: Origination rate not portfolio yield; composition effects; missing exited banks. Illustrative, undiscounted 24-month project ROI only: budget $125k (development/data/maintenance), annual net benefit $100k after direct execution friction, launch delay 6 months, driver $200m monitored bank exposure × 5 bp. ROI=(B*(24-d)/12-C)/C=20.0%; at 50% benefit -40.0%; zero benefit −100%; annual break-even $83.3k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
