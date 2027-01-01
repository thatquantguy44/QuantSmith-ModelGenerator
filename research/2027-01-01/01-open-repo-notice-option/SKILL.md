# SKILL — Open repo asymmetric notice-option pricing
A — Securities finance | US/UK repo | 01 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: notice-hazard-research
description: Research Open repo asymmetric notice-option pricing with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: public ICMA open-repo conventions and OFR rates; no transaction notice data.
2. Freeze trade_id, notice_days_by_party, quote_at, termination_notice_at, cash_due_at, replacement_rate; Decide before acceptance; notices only after actual receipt, use matched historical open/overnight quotes.
3. Manually solve one synthetic example using min_a E[sum_t N_t r_at Δ_t + k_t 1{replacement_t} + p_t shortfall_t]; a∈approved open/overnight offers; N cash, r rate, Δ year fraction, k replacement friction, p shortage penalty. Notice rights and cash limits hard.; include zero/missing and boundary cases.
4. Fit/replay Cheapest quoted rate, then Competing-risk termination hazard plus cash-ladder simulation; compare at identical capacity and friction.
5. Attack Informative termination; counterfactual quote selection; do not infer absent notice as perpetual maturity; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 5% lower realized or defensibly replayed all-in funding cost; no extra missed cash needs.
