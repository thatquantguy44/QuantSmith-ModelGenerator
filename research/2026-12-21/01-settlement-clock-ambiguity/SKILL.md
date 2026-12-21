---
name: settlement-clock-ambiguity
description: Research settlement clock ambiguity with point-in-time evidence and falsification.
---

# 01 — SFT Settlement Clock Ambiguity and False-Fail Classification

**A — Securities finance | US securities finance / cross-border message feeds | Priority 97/100 | Proposal only**

Trigger when analyst requests SFT Settlement Clock Ambiguity and False-Fail Classification. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate message_id, service, message_type, source_zone, offset, fold, local_time, business_date, received_at, finality_at, cutoff_version against schema and clock: At each receipt compare only known cutoff notices and confirmed finality messages; later extensions become new versions. (2) Compute For message m let U(m) be valid UTC instants given zone, offset, fold and versioned business-date rules. Classify late only if min U(m)> cutoff c; timely only if max U(m)<=c; otherwise abstain. Empty U is invalid. c is the message-type cutoff known at decision; never substitute receipt time for finality. (3) compare Naive local date plus fixed cutoff and Typed temporal validator with interval classification, challenger Property-based replay with tzdb and versioned schedule automaton. (4) Run DST fold/gap, offset disagreement, Sunday funds business date, late cutoff notice; assess False alert precision/recall, ambiguity abstention, p99 latency. (5) Report evidence, constraints, scenario economics and go/no-go: Detect 100% of seeded ambiguous or invalid clocks and reduce adjudicated false-fail alerts by 25%, with zero missed known genuine fails. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).
