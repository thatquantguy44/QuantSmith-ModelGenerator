# SKILL — Asynchronous collateral close-to-close margin basis
A — Securities finance | US/Asia cross-border repo | 04 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: async-marks-research
description: Research Asynchronous collateral close-to-close margin basis with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: OFR collateral/tenor context; no synchronized instrument prices.
2. Freeze instrument_id, close_ts, price, FX_ts, proxy_ticks, official_mark_at, collateral_qty; Compute at scheduled review; use only then-observed proxy prices, next common mark for labels.
3. Manually solve one synthetic example using V*_t=Σ_i q_i P_i(t_i) FX_i(t_i)(1-h_i)(1+β_i r_proxy(t_i,t)); q units, prices local, FX base per local, h haircut; proxy return estimated only from past overlaps; uncertainty bands and official margin remain authoritative.; include zero/missing and boundary cases.
4. Fit/replay Carry last official marks unchanged, then As-of proxy-adjusted valuation interval; compare at identical capacity and friction.
5. Attack Future market close leakage; stale FX; proxy hedge error during holidays; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 10% lower synchronized mark MAE and 20% fewer false diagnostic alerts; no official margin suppression.
