---
name: loan-tender-election-fulfillment
description: "Voluntary Tender Election Fulfillment on Open Loans research workflow for US/EU equity lending"
---
# Reusable research skill
**QMG-20261218-05 | A — Securities finance | US/EU equity lending | draft design, not implemented**

Trigger: Fulfill owner-authorized elections before cutoff without overriding rights.

1. Read SPEC and source rights; reconstruct election,loan,owner authorization,option,cutoff,return ack,settlement; proration only when released; decisions before approved deadline at decision time.
2. Build synthetic positive and negative fixtures, including weighted unmet, expense, deadlines; revoked election and revised cutoff.
3. Run/verify baseline first-come recall before candidate deadline min-cost flow; compare advanced stochastic completion and tender proration only if warranted.
4. Freeze splits and costs, test hypothesis: Reduce weighted unmet eligible elections 10%, zero unauthorized instructions.
5. Stress tender eligibility and acceptance distinct; no overrides; abstain if source missing or identification fails.
6. Emit proposed run_manifest.json, metrics.json, claims.md, review.md and truthful HANDOFF. No executable skill assumed.
