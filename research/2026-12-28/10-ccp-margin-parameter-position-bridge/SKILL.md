---
name: ccp-margin-parameter-position-bridge
description: Evaluate cleared sft margin parameter-versus-position change attribution with point-in-time inputs and explicit falsification.
---

# Cleared SFT margin parameter-versus-position change attribution

Q27-10 | A — Securities Finance | US/EU cleared securities financing

1. Resolve decision and units: M(P,theta); phi_P=0.5*[M(P1,t0)-M(P0,t0)+M(P1,t1)-M(P0,t1)]; phi_theta=DeltaM-phi_P; P portfolio, theta approved parameter/model version. If counterfactual valuations unavailable return unidentified residual; same units and model scope.
2. Load public references; document BIS transparency policy and public repo aggregates; not access to CCP calculator parameters. and never substitute aggregates for missing granular labels.
3. Freeze cutoff: At margin publication using both archived parameter versions; no future parameter release in forecast.
4. Build Explain change using notional change only, then Two-factor symmetric attribution and versioned margin adapter; optional Multi-factor Shapley bridge with bounded residuals and stress simulation.
5. Replay If old model executable unavailable, label residual rather than invent old valuation. and check Current calculator overwrites historical parameters; nonlinear interaction ignored.
6. Apply gate Exact attribution on supported synthetic cases, 10% lower margin-change MAE and 20% fewer unexplained review dollars. Return evidence manifest, metrics, costs, failed tests and abstentions. Do not declare deployment or benefits. BLOCKED: implementation and rights.
