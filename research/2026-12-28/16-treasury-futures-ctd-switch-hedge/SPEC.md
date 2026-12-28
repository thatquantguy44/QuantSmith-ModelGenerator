# Treasury futures cheapest-to-deliver switch-aware DV01 hedge

Q27-16 | B — Domestic & Global Markets | US rates futures and bond portfolios

## Hypothesis
10% lower hedge P&L RMSE at comparable cost and margin; zero position cap breaches.

## Formulation
min_x sum_s p_s (DV01_port,s - x*DV01_ctd(s)/CF_ctd(s))^2 + lambda*c*abs(x-x0); x integer futures contracts with consistent par scaling; c cost, CF conversion factor, p scenario weights; CTD chosen by minimum delivery cost including carry; margin and position caps.

REQ-Q27-16-01: implement Scenario CTD selection and integer hedge sizing against Current CTD DV01 hedge.
REQ-Q27-16-02: enforce At rebalance using then-published delivery basket and quotes; no ex-post delivered security.
REQ-Q27-16-03: reproduce Scenario shifts CTD to different duration; single-bond assumption must fail fixture.
NFR-Q27-16-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-16-01: 10% lower hedge P&L RMSE at comparable cost and margin; zero position cap breaches.
AC-Q27-16-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: CME publishes conversion factors, Treasury security metadata; synchronized cash/futures execution quotes required. Licensed: Executable bond/futures quotes, carry/financing curve and margin assumptions. Permissioned: Approved bond risk exposure and hedge limits.
Risks: Lookahead from realized delivery, stale cash marks, inconsistent notional units.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 145; annual benefit 100 net of incremental execution frictions, launch delay 7 months; driver $500m eligible annual hedge turnover x 2 bp net. Undiscounted ROI = (B*(24-d)/12-C)/C = -2.3%; at 50% benefit -51.1%; zero benefit -100%; break-even annual benefit 102.4k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
