# SPEC — Repo Haircut–Rate Joint Quote Frontier
ID QMG-20261211-03; A — Securities finance; US Treasury bilateral repo; status draft.
## Decision and falsification
A low quoted rate can require expensive additional collateral; comparing only rates misranks competing offers.
H1: Matched haircut-rate offers yield at least 5% lower all-in financing cost at identical exposure and minimum risk constraints.
H0: Lowest eligible rate is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
min_j N r_j Δ + c N h_j/(1−h_j) Δ + f_j; N cash, r rate, c opportunity cost, h haircut fraction, f fees; 0≤h<1, eligibility and risk constraints.
## Inputs and clocks
RFQ × simultaneous quote pair: cash, collateral value, haircut convention, executable rate, term, fees, risk terms. Before quote expiry; only alternatives executable at identical decision time. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Lowest eligible rate; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Cost-normalized Pareto frontier; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Net cost per cash dollar, quote coverage; ≥5% improvement, no higher approved risk or legal violations.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Negative haircut or alternative convention, expired quote, package/netting confounding; reject invalid conversion.
## Economics
Illustrative only: total 24-month project cost $140k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $120k after 6 months. Lever: $800m eligible average financed cash × 1.5bp annual savings net = $120k. Base ROI 28.6%, 50% benefit ROI -35.7%, zero benefit −100%; break-even annual benefit $93.3k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.
