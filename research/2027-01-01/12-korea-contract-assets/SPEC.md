# SPEC — Korea contract-asset conversion and cash realization
B — Domestic/global quant | Korean industrial equities | 12 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-12-01 decision and falsifiable hypothesis
Revenue recognized ahead of unconditional billing can create contract assets; reported backlog or revenue alone may miss cash realization risk.
H1: 10% lower next-four-quarter cash conversion MAE; 98% evidence precision. H0: not materially improved or unsafe.
## REQ-12-02 mathematical contract
CA_t=CA_{t−1}+U_t−B_t−I_t+u_t; CA contract assets, U unbilled earned revenue, B transfers to receivables, I impairment, u other changes; cash target separate; B≥0 when observable.
## REQ-12-03 data
corp_code, disclosure_receipt, contract_asset, transfers, impairment, cashflow, consolidated_scope. After original DART disclosure; use original receipt, not regenerated bulk snapshot
## NFR-12-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-12-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-12-01 baseline and acceptance
Lagged revenue and receivables growth → Evidence-backed contract-asset bridge and panel model → Competing conversion/impairment hazards with partial identification. 10% lower next-four-quarter cash conversion MAE; 98% evidence precision.
Risks: Revisions; confusing billing with cash; survivorship of contractors; KRW units. Illustrative, undiscounted 24-month project ROI only: budget $120k (development/data/maintenance), annual net benefit $110k after direct execution friction, launch delay 5 months, driver $220m monitored exposure × 5 bp. ROI=(B*(24-d)/12-C)/C=45.1%; at 50% benefit -27.4%; zero benefit −100%; annual break-even $75.8k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
