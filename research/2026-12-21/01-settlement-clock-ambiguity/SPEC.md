# 01 — SFT Settlement Clock Ambiguity and False-Fail Classification

**A — Securities finance | US securities finance / cross-border message feeds | Priority 97/100 | Proposal only**

## Testable economics
Local timestamps and business dates can disagree; a false fail can trigger needless replacement or penalties.
H1: Detect 100% of seeded ambiguous or invalid clocks and reduce adjudicated false-fail alerts by 25%, with zero missed known genuine fails.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
For message m let U(m) be valid UTC instants given zone, offset, fold and versioned business-date rules. Classify late only if min U(m)> cutoff c; timely only if max U(m)<=c; otherwise abstain. Empty U is invalid. c is the message-type cutoff known at decision; never substitute receipt time for finality.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $95k; launch month 3; annual net operating benefit $115k, assumption 1,000 resolved false exceptions/year × $115 net avoidable handling cost. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +111.8%; 50% realization +5.9%; zero benefit −100%; break-even annual benefit $54.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate message_id, service, message_type, source_zone, offset, fold, local_time, business_date, received_at, finality_at, cutoff_version and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Naive local date plus fixed cutoff and Typed temporal validator with interval classification on matched decision sets. AC-02: Detect 100% of seeded ambiguous or invalid clocks and reduce adjudicated false-fail alerts by 25%, with zero missed known genuine fails.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test DST fold/gap, offset disagreement, Sunday funds business date, late cutoff notice.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: message_id, service, message_type, source_zone, offset, fold, local_time, business_date, received_at, finality_at, cutoff_version. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: DST fold/gap, offset disagreement, Sunday funds business date, late cutoff notice; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
