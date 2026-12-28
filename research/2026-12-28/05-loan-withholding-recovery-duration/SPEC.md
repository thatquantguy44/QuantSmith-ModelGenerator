# Securities-loan withholding recovery cash duration

Q27-05 | A — Securities Finance | US-source distributions / cross-border owners

## Hypothesis
10% more verified recovered PV per review hour at equal staffing; zero seeded ineligible claims recommended.

## Formulation
PV_loss=W-sum_k p_k R_k/(1+r)^(t_k/365); W withheld cash, R_k eligible refund in scenario k, t_k days to receipt, r discount rate; sum p_k<=1, R_k<=W, no claim without verified eligibility. Compare authorized review priority by recoverable PV per analyst hour.

REQ-Q27-05-01: implement Competing-risk recovery timing and evidence-based priority against Rank by gross withheld amount.
REQ-Q27-05-02: enforce At payment posting or claim status update; never use eventual refund amount until posted.
REQ-Q27-05-03: reproduce Unverified treaty documentation must return abstention, even if historical recovery is high.
NFR-Q27-05-01: deterministic reruns with fixed seed, immutable manifests, no sensitive public output; target p95 < 2 seconds for a single decision on synthetic local fixtures, batch fit tracked separately; benchmark before claiming.
AC-Q27-05-01: 10% more verified recovered PV per review hour at equal staffing; zero seeded ineligible claims recommended.
AC-Q27-05-02: no future-available input, no rights violation, no hard constraint violation; reject unsupported units and missing permissions.

Data: IRS guidance describes substitute payments and withholding; no refund eligibility or timing for any specific owner. Licensed: Tax event reference feed and official FX marks. Permissioned: Approved tax documentation, claim status, cash receipts and adjudicated eligibility.
Risks: Informative censoring, treaty assumptions, survivor-only successful claims.
Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 125; annual benefit 90 net of incremental execution frictions, launch delay 6 months; driver 900 eligible review cases x $100 incremental net recovery. Undiscounted ROI = (B*(24-d)/12-C)/C = +8.0%; at 50% benefit -46.0%; zero benefit -100%; break-even annual benefit 83.3k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
