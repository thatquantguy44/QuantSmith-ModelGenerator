# 01 — SFT Settlement Clock Ambiguity and False-Fail Classification

**A — Securities finance | US securities finance / cross-border message feeds | Priority 97/100 | Proposal only**

## Problem and value
Local timestamps and business dates can disagree; a false fail can trigger needless replacement or penalties. Decision value: 1,000 resolved false exceptions/year × $115 net avoidable handling cost (hypothetical).

## Hypothesis and mathematics
Detect 100% of seeded ambiguous or invalid clocks and reduce adjudicated false-fail alerts by 25%, with zero missed known genuine fails.

For message m let U(m) be valid UTC instants given zone, offset, fold and versioned business-date rules. Classify late only if min U(m)> cutoff c; timely only if max U(m)<=c; otherwise abstain. Empty U is invalid. c is the message-type cutoff known at decision; never substitute receipt time for finality.

## Data and decision time
Domain fields: message_id, service, message_type, source_zone, offset, fold, local_time, business_date, received_at, finality_at, cutoff_version. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
At each receipt compare only known cutoff notices and confirmed finality messages; later extensions become new versions.

- [Public foundation](https://www.frbservices.org/resources/financial-services/fedwire-securities-resources/fedwire-securities-service-schedule-fedpayments-manager-securities-hours-availability/) — Fedwire publishes message-specific cutoffs and may extend them; historic extensions must be separately archived.
- [Public foundation](https://www.frbservices.org/resources/financial-services/wires/fedwire-funds-service-national-settlement-service-operating-hours/) — Funds business date can start on the preceding calendar day; message-specific schedule applies.
Licensed: Custodian message schemas and calendar history. Permissioned: Approved adjudicated fail logs and timezone metadata.

## Methods and evaluation
Primary gate (preregister): Detect 100% of seeded ambiguous or invalid clocks and reduce adjudicated false-fail alerts by 25%, with zero missed known genuine fails. Metrics: False alert precision/recall, ambiguity abstention, p99 latency. Compare Naive local date plus fixed cutoff vs Typed temporal validator with interval classification vs Property-based replay with tzdb and versioned schedule automaton with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: DST fold/gap, offset disagreement, Sunday funds business date, late cutoff notice. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $95k; launch month 3; annual net operating benefit $115k, assumption 1,000 resolved false exceptions/year × $115 net avoidable handling cost. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +111.8%; 50% realization +5.9%; zero benefit −100%; break-even annual benefit $54.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium / high synthetic feasibility. Publication contribution: Formal temporal semantics for settlement classification; academic novelty unproven. Archive distinction: Calendar bridge planned settlement feasibility; this classifies observed messages and ambiguity, not routes.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using zoneinfo, tzdata, hypothesis, pydantic; shared PIT/source/economics modules. BLOCKED for empirical validation: Custodian message schemas and calendar history; Approved adjudicated fail logs and timezone metadata. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
