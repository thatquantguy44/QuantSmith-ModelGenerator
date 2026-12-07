---
name: borrower-return-batching
description: "Research Borrower-Initiated Return Batch Timing and Relending with point-in-time evidence and falsifiable evaluation."
---
# Skill — A03 — Borrower-Initiated Return Batch Timing and Relending
Trigger: Borrower returns release inventory irregularly; batch timing can make same-day relending infeasible.
Prerequisites: source rights, decision clock, approved constraints and schema (loan_id, return_notice_time, actual_settlement_time, security, shares, relending demand, cutoffs).
1. Verify Predict on received return notice; only settlement confirmation permits new delivery; retain censored outstanding loans. and archive source/vintage.
2. Generate late partial return and cancellation after notice; censored loan still open; record expected negative outcome.
3. Build Fixed expected return lag plus settled-only FIFO with matched costs; implement Competing-risk return completion survival and time-window assignment only after baseline gate.
4. Evaluate idle-share-hours, settlement SLA, net fee, failed deliveries; stress Borrower return notices not guaranteed; competing recalls and endogenous demand.; compare Semi-Markov discrete event simulation with demand scenarios only if justified.
5. Stop if ≥10% fewer idle-share-hours and no incremental failed delivery on matched replay is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.
