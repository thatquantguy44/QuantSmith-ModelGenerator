# SPEC — Collateral Reservation Conservation and Double-Pledge Proof
QMG-20261204-03 | A — Securities finance | US and European custody/secured finance | Draft v0.1

## Problem and decision
Parallel workflows can reserve the same unencumbered lot before settlement confirmation, even when legal reuse is forbidden. Reject conflicting collateral reservations before release or transfer.

## Falsifiable H1
An event-sourced conservation validator rejects every synthetic unauthorized double-pledge case and cuts false inventory exceptions by 30% versus static balance reconciliation.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
For lot i, F_i(t)=B_i(t)-P_i(t)-R_i(t), with B settled owned quantity, P legally encumbered quantity, R outstanding exclusive reservations; require F_i>=0, transitions atomically versioned; permitted reuse separately modeled by rights-specific subledger.
``

## Data and clock
Grain: custody lot × legal account × event ID × sequence. Required: Settled quantity, reservation/pledge/release IDs, ownership, reuse rights, versions, acknowledgments, event times. Before accepting each proposed reservation; only confirmed prior settlement/release events can increase usable balance. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: End-of-day account balance reconciliation.
- Candidate: Serializable event-sourced lot ledger and invariant checker.
- Advanced: Formal state-machine model checking and bounded concurrency fuzzing.
- Evaluation: Unauthorized allocations, false blocks, replay reproducibility, p99 validation latency.
- Go/no-go: Zero unauthorized allocations across adversarial fixtures; >=30% lower false blocks on adjudicated cases; p99 <=100 ms prototype target.
- Main risk: Custody feeds may not expose lot rights; ambiguous acknowledgments; legal reuse must not be inferred.
- Negative tests: Duplicate reserve, concurrent write, late release, partial cancellation and unknown rights must fail closed.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $100k; annual operating benefit after direct incremental execution costs $150k; launch delay 4 months; benefit accrued uniformly for 20 months = $250.0k. Net project ROI=(benefit−cost)/cost=+150.0%; half-benefit sensitivity +25.0%; zero benefit −100%. Lever: manual exception and incident savings. Assume 2,000 reviewed exceptions/year × 0.5 hours × $100/hour plus $50k demonstrably avoidable incident cost = $150k/year; no tail-loss monetization without evidence. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium. Production feasibility: Very high for synthetic control prototype. Publication potential: Formal verification in financial operations; novelty against papers unproven. Archive comparison: Prior reuse-chain stress estimated network capacity; this is a transactional safety invariant for non-reusable owned lots, not contagion.

## Source ladder
- [DTCC rules and procedures](https://www.dtcc.com/legal/rules-and-procedures) — Public reference for custody, settlement and clearing rule documents; not an authorization or participant-level event feed. (page checked 2026-12-04).
- [ICMA repo default FAQ](https://www.icmagroup.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/26-what-happens-to-repo-in-a-default/) — Describes default valuation choices and netting under GMRA versions; actual contracts and legal review control. (page checked 2026-12-04).
Licensed: Licensed custody reference schemas if required. Permissioned: Approved custody event stream, rights flags, reservation transaction logs. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Requirements / acceptance
- REQ-01: schema at custody lot × legal account × event ID × sequence; AC-01: reject unavailable/revised-forward observations and unit mismatches.
- REQ-02: implement End-of-day account balance reconciliation; AC-02: reconcile synthetic baseline and decision costs, with matched feasible opportunities.
- REQ-03: implement Serializable event-sourced lot ledger and invariant checker; AC-03: reproduce frozen holdout and meet gate: Zero unauthorized allocations across adversarial fixtures; >=30% lower false blocks on adjudicated cases; p99 <=100 ms prototype target.
- REQ-04: emit Unauthorized allocations, false blocks, replay reproducibility, p99 validation latency; AC-04: quantify uncertainty, capacity and negative scenarios, not only means.
- NFR-01: deterministic replay with config/data hashes; AC-05: repeat identical synthetic run, check Duplicate reserve, concurrent write, late release, partial cancellation and unknown rights must fail closed.
- NFR-02: fail closed on unauthorized rights/data and action; AC-06: no restricted data in artifacts and no unapproved actions.

Non-goals: live orders, legal certification, empirical claims from public proxies, or automated production approval.
