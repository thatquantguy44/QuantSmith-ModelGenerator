# README — Repo Collateral Substitution Right Option Premium
A — Securities finance | US and European repo | ID 07
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**07 · Repo Collateral Substitution Right Option Premium** (A — Securities finance; US and European repo; priority 91/100)

Problem: Quoted financing rates may ignore the value of a contractual future substitution right. Decision/value: Price a substitution right at origination, not choose individual swaps after inception. H1: Option premium improves realized total economics forecast 10% versus ignoring rights.

Formulation: O=E[C_hold−min_a C_a] with no-action available (same scenario and feasible action set); USD cost difference discounted across allowable times; substitute only if coverage, eligibility and consent satisfied.

Data/time: agreement right and notice period, eligible collateral state, forward carry, substitution fee and observed quotes; freeze initial information before trade. Baseline: same rate for optional and nonoptional deals. Candidate: scenario option value with constrained exercise. Advanced: least-squares Monte Carlo and robust eligibility scenarios. Gate: ≥10% lower cost forecast MAE; option value≥0 under free exercise. Risk: counterfactual quotes sparse; rights may be conditional or costly. Difficulty/feasibility: high/medium. Publication direction: Embedded collateral options. Novelty: Not prior lot-level substitution optimizer: ex ante right valuation and quote.

Hypothetical 24-month total project expenditure $155k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 7 months. Driver: $600m eligible average notional × 1.5 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-17.7%; at half benefit -58.9%; at zero benefit −100%; annual break-even $109.4k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [ICMA collateral management FAQ](https://www.icmagroup.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/20-how-do-repo-parties-ensure-they-have-enough-collateral/rss). Licensed: executable collateral carry and rates. Permissioned: authorized repo agreements and substitution histories. Tools (proposed): numpy,scipy,cvxpy.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
