# SKILL — BOJ SLF consecutive-use ceiling and scarcity
A — Securities finance | Japan government bond repo | 06 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: slf-cap-research
description: Research BOJ SLF consecutive-use ceiling and scarcity with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: BOJ publishes issue-level SLF results and July 2026 operation outline.
2. Freeze issue_id, public_operation_date, accepted_qty, rule_version, publication_ts, specific_repo_rate; Daily after BOJ result publication; rule changes from published effective dates; unknown issue user counts bounded.
3. Manually solve one synthetic example using Qτ(specialness_{i,t+5}|X)=α_i+β max(0,n_it-L_it+1)+γX; n observed consecutive issue-use proxy, L published cap, X prior scarcity and issue controls; actual counterparty eligibility unobserved; use bounds and exceptions.; include zero/missing and boundary cases.
4. Fit/replay Lagged specialness and aggregate SLF amount, then Policy-versioned panel quantile model; compare at identical capacity and friction.
5. Attack Treating public issue run as individual participant run; policy endogeneity; exempt rolls; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 10% lower five-session pinball loss; stable across issue holdouts; no causal claim absent identification.
