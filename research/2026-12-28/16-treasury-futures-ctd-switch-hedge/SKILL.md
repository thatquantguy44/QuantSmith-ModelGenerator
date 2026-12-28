---
name: treasury-futures-ctd-switch-hedge
description: Evaluate treasury futures cheapest-to-deliver switch-aware dv01 hedge with point-in-time inputs and explicit falsification.
---

# Treasury futures cheapest-to-deliver switch-aware DV01 hedge

Q27-16 | B — Domestic & Global Markets | US rates futures and bond portfolios

1. Resolve decision and units: min_x sum_s p_s (DV01_port,s - x*DV01_ctd(s)/CF_ctd(s))^2 + lambda*c*abs(x-x0); x integer futures contracts with consistent par scaling; c cost, CF conversion factor, p scenario weights; CTD chosen by minimum delivery cost including carry; margin and position caps.
2. Load public references; document CME publishes conversion factors, Treasury security metadata; synchronized cash/futures execution quotes required. and never substitute aggregates for missing granular labels.
3. Freeze cutoff: At rebalance using then-published delivery basket and quotes; no ex-post delivered security.
4. Build Current CTD DV01 hedge, then Scenario CTD selection and integer hedge sizing; optional Robust multi-key-rate hedge across delivery option regimes.
5. Replay Scenario shifts CTD to different duration; single-bond assumption must fail fixture. and check Lookahead from realized delivery, stale cash marks, inconsistent notional units.
6. Apply gate 10% lower hedge P&L RMSE at comparable cost and margin; zero position cap breaches. Return evidence manifest, metrics, costs, failed tests and abstentions. Do not declare deployment or benefits. BLOCKED: implementation and rights.
