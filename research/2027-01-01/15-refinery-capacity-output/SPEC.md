# SPEC — US refinery capacity denominator and product-yield risk
B — Domestic/global quant | US energy commodities and equities | 15 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-15-01 decision and falsifiable hypothesis
Utilization can rise while physical output falls if capacity shrinks; product yields vary with slate.
H1: 10% lower four-week distillate output MAE; secondary crack hedge only after cost test. H0: not materially improved or unsafe.
## REQ-15-02 mathematical contract
Q_{p,t}=K_t u_t y_{p,t}; K operable capacity barrels/day, u comparable utilization, y product yield; account for processing gains, product aggregation and unit conversions, no forced sum-to-one; forecast product supply.
## REQ-15-03 data
PADD, capacity_vintage, utilization, input_bpd, product_output, publication_ts. At EIA weekly release; capacity vintage frozen; no future maintenance reports
## NFR-15-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-15-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-15-01 baseline and acceptance
Utilization-only seasonal regression → Capacity × utilization × yield bridge → Hierarchical PADD state-space yield and maintenance scenarios. 10% lower four-week distillate output MAE; secondary crack hedge only after cost test.
Risks: Latest capacity denominator, future output, processing gain mishandling. Illustrative, undiscounted 24-month project ROI only: budget $110k (development/data/maintenance), annual net benefit $90k after direct execution friction, launch delay 5 months, driver $180m monitored exposure × 5 bp. ROI=(B*(24-d)/12-C)/C=29.5%; at 50% benefit -35.2%; zero benefit −100%; annual break-even $69.5k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
