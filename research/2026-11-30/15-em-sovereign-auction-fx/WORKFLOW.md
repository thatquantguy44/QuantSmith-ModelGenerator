# WORKFLOW — Emerging-Market Sovereign Auction Tail and Currency Forward Stress
**QMG-20261130-15 | B — Domestic/global quant markets | South Africa and Indonesia local sovereign bonds and FX forwards | priority 92/100 | proposed design**

1. **Data:** Check satreas provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Do post-publication tail z-scores forecast 2-day local FX forward basis changes after global dollar and sovereign supply controls? Outcome and decision are measured after Use official auction result published at local time; decision at next executable forward quote; Indonesian export controls published before release only.
3. **Baseline:** Replay Global USD plus local-rate beta using only as-of fields and constraints: Pre-auction yield must exist and be timestamped; country capital controls and deliverable/NDF distinctions override trade plan.
4. **Candidate:** Try country-hierarchical auction-tail local projection; use cross-country causal shock decomposition and risk-limited FX hedge only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Stop if effect fails in both countries or post-cost hedging does not improve expected shortfall.) and negative test (Substitute final auction tail before official release; reject any benefit from pre-publication leakage.).
6. **Review:** Independent finance and data-rights review examines Deduct country-specific local-bond and FX-forward/NDF spread, carry and settlement frictions. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.
