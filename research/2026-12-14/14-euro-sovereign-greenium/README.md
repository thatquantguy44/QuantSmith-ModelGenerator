# README — Euro Sovereign Greenium Liquidity-Matched Twin Curve
B — Domestic/global quant | Germany/France euro rates | ID 14
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**14 · Euro Sovereign Greenium Liquidity-Matched Twin Curve** (B — Domestic/global quant; Germany/France euro rates; priority 94/100)

Problem: Observed green bond spreads conflate green preference with coupon, duration and liquidity. Decision/value: Evaluate relative-value hedge only after matching conventional sovereign twins. H1: Liquidity-adjusted twin model reduces heldout spread forecast RMSE 10% versus raw yield gap.

Formulation: g=y_green−Σw_j y_j; yields bp, w≥0,sum w=1, matched DV01/key-rate exposures within tolerance; hedge costs and bid/ask included.

Data/time: bond issuance terms, point-in-time quotes and sizes, liquidity, matched universe; decision after synchronized executable quotes. Baseline: nearest-maturity conventional bond yield difference. Candidate: duration/key-rate constrained matching regression. Advanced: state-space liquidity and clientele decomposition. Gate: ≥10% lower holdout RMSE and positive after-cost paper value before execution. Risk: selection and liquidity confounding; greenium not causal without identification. Difficulty/feasibility: medium-high/medium. Publication direction: Matched sovereign environmental-label pricing; builds on Banque de France study. Novelty: Distinct from sovereign curve shock, carbon futures or bank funding spread.

Hypothetical 24-month total project expenditure $140k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 6 months. Driver: $50m eligible hedged exposure × 20 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+7.1%; at half benefit -46.4%; at zero benefit −100%; annual break-even $93.3k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [Banque de France working paper on greenium](https://www.banque-france.fr/en/publications-and-statistics/publications/pricing-green-bonds-greenium-dynamics-and-role-retail-investors). Licensed: licensed sovereign green/conventional executable quotes and reference data. Permissioned: approved risk and hedge-cost inputs. Tools (proposed): scipy,cvxpy,statsmodels.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
