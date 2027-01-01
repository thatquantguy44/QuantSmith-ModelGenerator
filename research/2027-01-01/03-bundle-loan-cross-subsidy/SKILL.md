# SKILL — Securities-loan package cross-subsidy frontier
A — Securities finance | US equities lending | 03 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: bundle-solver-research
description: Research Securities-loan package cross-subsidy frontier with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: ICMA SFT definitions and licensed vendor documentation provide context only.
2. Freeze package_id, leg_security, quantity, fee, quote_at, indivisible_flag, eligible_inventory, acceptance; Freeze simultaneous quote menu before award; retain rejected packages.
3. Manually solve one synthetic example using max_x sum_b x_b[Σ_i q_bi(f_bi-c_i)T_bi - K_b]; x_b∈{0,1}, Σ_b q_bi x_b≤I_i, approved package terms, exposure limits; q shares valued consistently, f and c annual dollar contribution per share, T years, K package fixed cost.; include zero/missing and boundary cases.
4. Fit/replay Accept highest standalone fee opportunities, then Set-packing MILP on feasible quoted bundles; compare at identical capacity and friction.
5. Attack Only winning packages observed; invented independent leg fills; selection bias; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 5% higher net package contribution at same fill rate (within 2 pp), zero capacity violations.
