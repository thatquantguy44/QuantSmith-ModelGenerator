# SKILL — Repo outstanding-to-turnover dwell-time bounds
A — Securities finance | European repo | 09 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: dwell-bounds-research
description: Research Repo outstanding-to-turnover dwell-time bounds with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: ICMA survey October 13 2026 reports outstanding stock; pulse reports estimated turnover; December observation not yet verified.
2. Freeze sample_id, snapshot_date, stock, flow_window, entry_turnover, side_basis, release_date, tenor; Semiannual after survey publication; snapshot is not average stock; stress alternative bounds.
3. Manually solve one synthetic example using Under stationarity and matched entry flow V, mean notional-weighted dwell D=E[S]/E[V]; with S∈[S_L,S_U], V∈[V_L,V_U], D∈[S_L/V_U,S_U/V_L]; V>0; adjust for both-side counting, open trades and sample scope.; include zero/missing and boundary cases.
4. Fit/replay Raw snapshot stock/average turnover ratio, then Interval Little-law accounting with coverage flags; compare at identical capacity and friction.
5. Attack Double-counted repos, unmatched sample, estimated turnover, renewal counted as new entry; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 90% synthetic interval coverage and 10% better interval score than naive ratio; no marketwide point estimate when scopes differ.
