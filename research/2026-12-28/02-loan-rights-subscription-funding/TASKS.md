# Loaned-share rights subscription funding optimizer

Q27-02 | A — Securities Finance | US equities / transferable and nontransferable rights

- [ ] T1 / REQ-Q27-02-02 — BLOCKED: obtain and document coverage/rights for Corporate action feed, rights quotes and settlement fees; verify Public terms and DTC workflow do not establish borrower obligations or owner elections. and clock After announcement version and owner instruction are received, before applicable rights cutoff; later allotment excluded. DoD: source manifest and sample field lineage independently reviewed.
- [ ] T2 / AC-Q27-02-02 — BLOCKED: implement as-of adapter; test Lookahead via final subscription allotment; invalid transferable-right assumption. DoD: future rows rejected and historical population preserved.
- [ ] T3 / REQ-Q27-02-01 — BLOCKED: implement Manual exercise/sale workflow using announced deadline and synthetic golden outcomes for max sum_s p_s [x(P_s-K)+z R_s]-costs; b*x+z<=Q; K*x<=C; x,z integer nonnegative, x shares subscribed, b rights/share, z rights sold, Q confirmed rights, K subscription price, C approved funding, R_s right sale value, P_s resulting share value. Only owner-authorized actions; uncertain oversubscription not available. DoD: independently replicated baseline.
- [ ] T4 / REQ-Q27-02-03 — BLOCKED: implement Integer allocation with rights and cash conservation and negative fixture: Nontransferable rights and oversubscription rejected when not explicitly approved. DoD: fail-closed test and typed output.
- [ ] T5 / AC-Q27-02-01 — BLOCKED: run untouched comparison; 10% lower weighted missed authorized election value; zero unauthorized actions; cash and rights reconcile exactly. DoD: signed metrics report with intervals, capacity and costs.
- [ ] T6 / NFR-Q27-02-01 — BLOCKED: benchmark and shadow; Medium; high synthetic, conditional operations. DoD: reviewed logs, rollback and explicit human approval.
No executable task has been completed; these are design tasks.
