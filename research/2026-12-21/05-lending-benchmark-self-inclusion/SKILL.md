---
name: lending-benchmark-self-inclusion
description: Research lending benchmark self inclusion with point-in-time evidence and falsification.
---

# 05 — Securities-Lending Benchmark Self-Inclusion Bias

**A — Securities finance | US/EU equity lending | Priority 93/100 | Proposal only**

Trigger when analyst requests Securities-Lending Benchmark Self-Inclusion Bias. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate security_id, date, fee, weight, approved peer cohort, coverage, own contribution, fee convention against schema and clock: Peer snapshots as originally disseminated, not revised constituents; exclude evaluated participant only when permitted. (2) Compute Given weighted mean B=sum_j w_j f_j/W, B_-k=(WB-w_k f_k)/(W-w_k) for W>w_k. Bias B-B_-k; if contributor shares unknown bound using approved maximum weight and fee range; no reconstruction of confidential contributors. (3) compare Published aggregate benchmark and Leave-one-out matched peer estimator, challenger Partial-identification hierarchical benchmark with contributor uncertainty. (4) Run Single contributor, unknown weights, cash rebate sign mismatch; assess Bias, MAE, coverage, uncertainty width. (5) Report evidence, constraints, scenario economics and go/no-go: Leave-one-participant-out benchmark cuts known self-inclusion bias by 50% on independently adjudicated aggregates and improves holdout fee attribution MAE by 10%. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).
