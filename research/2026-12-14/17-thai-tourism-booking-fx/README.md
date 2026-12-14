# README — Thai Tourism Forward Bookings and Baht Receipt Risk
B — Domestic/global quant | Thailand EM FX | ID 17
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**17 · Thai Tourism Forward Bookings and Baht Receipt Risk** (B — Domestic/global quant; Thailand EM FX; priority 91/100)

Problem: Visitor arrivals are backward-looking; advance bookings may predict service-export cash receipts. Decision/value: Assess next-quarter THB risk using booking signal rather than total arrivals alone. H1: Advance bookings improve next-quarter tourism-receipts nowcast RMSE 10% and FX risk calibration relative to arrivals-only baseline.

Formulation: R_{t+h}=Σ_r N_{r,t+h} s_{r,t+h}; R=THB receipts, N=visitor stays, s=THB per stay; regional booking rates predict N subject to capacity; FX hedge evaluated separately.

Data/time: BOT booking/occupancy release, arrivals, receipts, FX and tourism season; first release timestamp, quarter ahead target. Baseline: seasonal arrivals and FX history. Candidate: mixed-frequency distributed lag. Advanced: hierarchical regional booking state-space and quantile FX model. Gate: ≥10% receipts RMSE reduction; FX Brier noninferior. Risk: bookings not realized stays; receipt data release vintages needed. Difficulty/feasibility: medium/high public nowcast, conditional FX. Publication direction: Leading services export and EM FX risk. Novelty: Distinct from Philippines remittance origin and Spain hotel: booking-led external receipt channel.

Hypothetical 24-month total project expenditure $125k (engineering, data, maintenance); annual incremental benefit $80k net of direct implementation/execution frictions; launch delay 5 months. Driver: $40m eligible FX hedge × 20 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+1.3%; at half benefit -49.3%; at zero benefit −100%; annual break-even $78.9k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [Bank of Thailand tourism indicators](https://app.bot.or.th/BTWS_STAT/statistics/ReportPage.aspx?language=eng&reportID=875). Licensed: historical FX executable data and tourism receipt vintages. Permissioned: approved exposure and hedge costs. Tools (proposed): statsmodels,polars,pymc.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
