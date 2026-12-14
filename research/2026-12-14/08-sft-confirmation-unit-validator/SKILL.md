---
name: sft-confirmation-unit-validator
description: "Research procedure for SFT Confirmation Unit and Quotation Semantics Validator"
---
# SKILL — SFT Confirmation Unit and Quotation Semantics Validator
A — Securities finance | US and international SFT | ID 08
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Trigger: Reject ambiguous units before downstream valuation or matching.
1. Confirm hypothesis and authorized clock/fields: paired confirmation fields and versioned schema plus approved convention definitions; validate at receipt before booking..
2. Register sources and units; build fixture 100 bp vs 1%; price per 100 vs per 1; haircut vs initial margin.
3. Calculate N_cash=N_face·p/u·(1−h); p=quoted price in units u per par; h=approved fractional haircut; r_bps=r_decimal×10^4; reject incompatible currencies/conventions; use Decimal.
4. Reproduce string/field equality; implement typed units and dimensional normalization; ablate SMT equivalence plus evidence-assisted schema mapping.
5. Evaluate 100% seeded unit error detection; ≥25% lower false breaks; stress normalization cannot override ambiguous legal terms; report negative/inconclusive results.
6. Produce manifest, claims, metrics and HANDOFF. If data absent, BLOCKED, not invented. Reusable units/temporal and evaluation modules; no executable skill currently installed.
