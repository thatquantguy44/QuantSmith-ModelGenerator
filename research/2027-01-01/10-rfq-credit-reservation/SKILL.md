# SKILL — Concurrent SFT RFQ credit reservation races
A — Securities finance | US repo and stock loan | 10 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: credit-reservations-research
description: Research Concurrent SFT RFQ credit reservation races with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: ICMA institutional repo background and Federal Reserve intermediary study; no quote logs.
2. Freeze credit_scope, quote_id, expiry_ts, exposure_delta, reservation_status, event_version, limit_version; At firm commitment, atomic limit and reservation snapshot; release only confirmed expiry/cancel.
3. Manually solve one synthetic example using E_c(t)+Σ_j R_j(t)≤L_c(t); R_j≥0 contingent incremental exposure under approved conservative scenario; atomic reserve/release/convert, no netting without authorization; optimize accepted net contribution subject to limits.; include zero/missing and boundary cases.
4. Fit/replay Independent pre-trade snapshot check, then Serializable reservation state machine and race replay; compare at identical capacity and friction.
5. Attack Counting accepted trades and reserved quote twice; out-of-order acknowledgements; quote cancellation not final; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate Zero seeded limit overshoots; 20% fewer false rejections at no increased actual limit breaches; synthetic p99 <100 ms target.
