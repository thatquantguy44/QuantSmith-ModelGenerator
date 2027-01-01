# SKILL — Loaned bond consent-fee entitlement reconciliation
A — Securities finance | US corporate bond lending | 08 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: consent-ledger-research
description: Research Loaned bond consent-fee entitlement reconciliation with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: EDGAR issuer filing search for publicly disclosed solicitations; no guarantee complete coverage.
2. Freeze bond_id, solicitation_version, record_date, consent_deadline, eligible_face, fee_basis, confirmed_consent_at, cash_received; At entitlement review use contemporaneous solicitation and authorized consent status; later payments only labels.
3. Manually solve one synthetic example using E_i=q_i a_i f_i J_i−d_i; q eligible face amount, a fee per unit convention, f FX if needed, J confirmed contractual/consent condition, d confirmed payment; ambiguous J yields interval not payable assertion.; include zero/missing and boundary cases.
4. Fit/replay Position × announced fee, then Evidence-linked conditional claim ledger; compare at identical capacity and friction.
5. Attack Assuming lender receives issuer fee automatically; revoked consent; post-deadline amendments; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 100% seeded unauthorized claims rejected; 25% fewer false entitlement breaks.
