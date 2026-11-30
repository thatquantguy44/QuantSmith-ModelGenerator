# WORKFLOW — Convertible Delta-Hedge Rebalance Borrow Demand
**QMG-20261130-07 | A — Securities finance | US convertible issuers and listed common equity | priority 91/100 | proposed design**

1. **Data:** Check trace provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Does contract-adjusted convertible delta exposure improve 5-day borrow-demand ranking >=5% NDCG over short-interest and issuance-size controls? Outcome and decision are measured after Read dated indenture and as-of option inputs; decide after filing and before daily stock-loan pricing cutoff.
3. **Baseline:** Replay Short interest plus new issue notional rank using only as-of fields and constraints: Issuance date and conversion adjustment effective dates; hedge sizing bounded by public issue outstanding.
4. **Candidate:** Try convertible terms parser + transparent delta approximation; use joint latent demand state-space model with issuance and unwind hazard only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Stop if NDCG lift <5% or realized net financing benefit <=0 in untouched issuers.) and negative test (Remove convertible term updates published after test decision; hold out issuers and restructurings.).
6. **Review:** Independent finance and data-rights review examines No inference that all hedgers borrow; synthetic exposure is an upper bound, not actual client behavior. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.
