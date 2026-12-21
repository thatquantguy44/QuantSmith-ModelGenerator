---
name: locate-expiry-censoring
description: Research locate expiry censoring with point-in-time evidence and falsification.
---

# 08 — Locate Request Expiry Censoring and Latent Demand Lifetime

**A — Securities finance | US stock loan | Priority 90/100 | Proposal only**

Trigger when analyst requests Locate Request Expiry Censoring and Latent Demand Lifetime. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate request_id, open_at, explicit_cancel_at, fill_at, administrative_expiry_at, followup_label, requested_qty against schema and clock: Feature cutoff at request arrival or decision; subsequent reopen and cancellation are labels, not predictors. (2) Compute T=min(T_fill,T_cancel,T_admin). Model cause-specific hazard lambda_k(t|X)=lambda_0k(t)exp(beta_k X) for fill/cancel; administrative expiry is right censoring only if conditional independence holds, otherwise sensitivity bounds. Active S(t)=exp(-int(sum_k lambda_k)du). Reserve <= authorized inventory. (3) compare Treat expiry as cancellation and Competing-risk survival with censored requests, challenger Joint informative censoring model with partial identification. (4) Run Expiry followed by fill, duplicate request, informative expiry; assess Integrated Brier, calibration, cost-weighted reservation error. (5) Report evidence, constraints, scenario economics and go/no-go: Competing-risk model reduces 60-minute active-demand Brier score by 10% versus expiry-as-cancel, verified against independent follow-up labels. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).
