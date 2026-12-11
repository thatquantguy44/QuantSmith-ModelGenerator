---
name: sft-principal-accrual
description: "Research workflow for Settlement-Aware SFT Principal Accrual Reconstruction; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Accrued balances may follow booked quantities rather than contract-defined settled principal during partial starts and returns.
1. Read SPEC and SOURCES; verify trade ID × settlement leg × day: signed cash, quantities, contractual accrual start/end basis, correction versions, rate and invoice. 2. Apply clock: At daily close use confirmed events and approved terms recorded before close; later correction produces a new version. 3. Build deterministic fixture and Booked notional times daily rate. 4. Run proposed Event-sourced decimal accrual ledger only after baseline parity. 5. Challenge Partial start, reversed payment, failed end leg, contractual trade-date exception; do not assume settled basis always applies. 6. Evaluate Dollar MAE and exception precision; ≥25% lower adjudicated absolute error and 100% seeded principal errors detected. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: SMT-checked conservation and independent reference calculator. Never invent outcomes or publish private inputs. Skill is documentation, not executable.
