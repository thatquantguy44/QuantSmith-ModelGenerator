# SPEC — BOJ SLF consecutive-use ceiling and scarcity
A — Securities finance | Japan government bond repo | 06 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-06-01 decision and falsifiable hypothesis
Facility usage can stop because eligibility is exhausted rather than because collateral scarcity abates.
H1: 10% lower five-session pinball loss; stable across issue holdouts; no causal claim absent identification. H0: not materially improved or unsafe.
## REQ-06-02 mathematical contract
Qτ(specialness_{i,t+5}|X)=α_i+β max(0,n_it-L_it+1)+γX; n observed consecutive issue-use proxy, L published cap, X prior scarcity and issue controls; actual counterparty eligibility unobserved; use bounds and exceptions.
## REQ-06-03 data
issue_id, public_operation_date, accepted_qty, rule_version, publication_ts, specific_repo_rate. Daily after BOJ result publication; rule changes from published effective dates; unknown issue user counts bounded
## NFR-06-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-06-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-06-01 baseline and acceptance
Lagged specialness and aggregate SLF amount → Policy-versioned panel quantile model → Latent counterparty eligibility model with interval bounds and regime holdouts. 10% lower five-session pinball loss; stable across issue holdouts; no causal claim absent identification.
Risks: Treating public issue run as individual participant run; policy endogeneity; exempt rolls. Illustrative, undiscounted 24-month project ROI only: budget $125k (development/data/maintenance), annual net benefit $100k after direct execution friction, launch delay 6 months, driver $500m monitored eligible funding × 2 bp assumed annual decision value. ROI=(B*(24-d)/12-C)/C=20.0%; at 50% benefit -40.0%; zero benefit −100%; annual break-even $83.3k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
