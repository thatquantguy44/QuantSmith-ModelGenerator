---
name: japan-crossholding-unwind
description: "Japanese Cross-Shareholding Unwind and Free-Float Supply research workflow for Japan equities"
---
# Reusable research skill
**QMG-20261218-15 | B — Domestic/global quantitative research | Japan equities | draft design, not implemented**

Trigger: Separate announced strategic stake reductions from realized float changes.

1. Read SPEC and source rights; reconstruct issuer,holder,report,share count,classification,release,split; freeze ownership and listing universe at decision at decision time.
2. Build synthetic positive and negative fixtures, including MAE, edge precision; merger/split/placebo.
3. Run/verify baseline lagged turnover + announcement flag before candidate bitemporal ownership graph panel; compare advanced matched staggered event analysis with pretrends only if warranted.
4. Freeze splits and costs, test hypothesis: Improve next-quarter turnover MAE 10% beyond announcements, ≥98% verified edge precision.
5. Stress transfer/reclassification not necessarily sale; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
