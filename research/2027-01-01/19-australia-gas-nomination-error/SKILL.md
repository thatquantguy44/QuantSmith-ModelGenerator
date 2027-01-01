# SKILL — Australia gas nomination-to-flow imbalance
B — Domestic/global quant | Australian energy markets | 19 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: gas-imbalance-research
description: Research Australia gas nomination-to-flow imbalance with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: AEMO GBB publishes nominations, flows and capacity outlooks; archive of first vintages unconfirmed.
2. Freeze facility_id, gas_day, nomination_vintage, published_at, actual_flow, direction, capacity; At nomination cutoff; actual flow and later revised nomination excluded; DST gas-day mapping.
3. Manually solve one synthetic example using e_{n,t}=F_{n,t}−N_{n,t|t0}; F realized flow, N frozen nomination, t0 pre-delivery cutoff; optimize buffer b≥0 min cb+E[p(e−b)^+]; facility capacity and direction limits.; include zero/missing and boundary cases.
4. Fit/replay Historical seasonal absolute deviation, then Vintage-aligned quantile imbalance model; compare at identical capacity and friction.
5. Attack Historical overwrites, changing nominations, outage notices after decision; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 10% lower next-day pinball loss; 5% lower modeled imbalance cost with zero capacity violations.
