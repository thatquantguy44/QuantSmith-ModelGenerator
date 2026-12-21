---
name: bilateral-portfolio-valuation
description: Research bilateral portfolio valuation with point-in-time evidence and falsification.
---

# 20 — Bilateral Portfolio Position Valuation Residual and Flow Bounds

**B — Domestic/global quant | Global developed/emerging equity and bond allocation | Priority 88/100 | Proposal only**

Trigger when analyst requests Bilateral Portfolio Position Valuation Residual and Flow Bounds. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate holder_economy, issuer_economy, asset_class, position, valuation_currency, release_vintage, return proxies against schema and clock: Use semiannual/annual observations only after IMF publication; December 2025 availability update Oct 7 2026; returns within reference window known at report publication. (2) Compute For bilateral position P_ab,t in reporting currency, residual F*=P_t-P_t-1(1+r_local)(1+r_fx); r are compatible asset and FX returns, not exact holdings returns. Bound F* across plausible duration/asset mixes; other adjustments remain unidentified. Aggregate only non-overlapping economy pairs. (3) compare Raw position change and lagged position and Valuation-adjusted bounded residual panel, challenger Hierarchical holdings return decomposition with interval uncertainty. (4) Run Mirror double counting, FX sign, missing positions, offshore residence versus nationality; assess Position forecast MAE, interval coverage, aggregation reconciliation. (5) Report evidence, constraints, scenario economics and go/no-go: Valuation-aware residual improves next-report-period external equity/debt exposure forecast MAE by 10% versus raw position changes. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).
