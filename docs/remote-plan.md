# Remote plan: one host, thin native clients on every OS

Status: a proposal written 2026-11-13. Nothing here is built and no gate is decided. Section 5 lists the choices; the owner picks, then the phases of section 7 start. Each recommendation is advice,
not a decision.

Marks used below: **[read]** means read in this repo at 82a4857 on 2026-11-13; **[web]** means a primary web page opened on 2026-11-13 by the author; **[agent]** means reported by a research subagent
with the source it named (section 11) and not opened again by the author; **[unverified]** means nobody confirmed it.

<!-- md-split:begin -->
- [1. What the owner asked (2026-11-13, his words)](remote-plan/01-what-the-owner-asked-2026-11-13-his-words.md) (9 lines): R1: "pc này của tao run fast harness, pc thứ 2 rất yếu và không có file gì
  để làm cả, nhưng có thể connect...
- [2. Verdict](remote-plan/02-verdict.md) (11 lines): It can be built, and the core is already shaped for it: every front end drives one `service::Service`, and...
- [3. What exists today](remote-plan/03-what-exists-today.md) (21 lines)
- [4. Target design](remote-plan/04-target-design.md) (35 lines): client: desktop GUI (Windows, Linux, macOS), later TUI, Android, iOS
- [5. Gates: the owner chooses](remote-plan/05-gates-the-owner-chooses.md) (52 lines): **GR1. Who owns the sessions on the host.**
- [5. Gates: the owner chooses (part 2)](remote-plan/05-gates-the-owner-chooses-2.md) (46 lines)
- [6. Rules and budgets every phase follows](remote-plan/06-rules-and-budgets-every-phase-follows.md) (27 lines): The rules of `docs/architecture-plan.md` section 3 and `AGENTS.md` stay: no async
  runtime, nothing new...
- [7. Phases](remote-plan/07-phases.md) (29 lines): Sizes are estimates (S, M, L), not measurements.
- [8. Per OS](remote-plan/08-per-os.md) (17 lines): The software renderer the desktop uses draws "western scripts" only **[agent]**; that is today's state on...
- [9. Risks and what nobody has confirmed](remote-plan/09-risks-and-what-nobody-has-confirmed.md) (12 lines): Managed OAuth is a beta: it may change or leave the free plan. Fallback: GR4 b, which
  needs no login code.
- [10. Not proposed, with the reason](remote-plan/10-not-proposed-with-the-reason.md) (8 lines): Sending the screen as video (remote desktop): heavy traffic, and a desktop layout on a phone.
- [11. Sources](remote-plan/11-sources.md) (29 lines): Read by the author **[web]**: [Cloudflare Managed...
- [12. The owner's corrections after the first draft (2026-11-13), not yet folded into sections 4 to 8](remote-plan/12-the-owner-s-corrections-after-the-first-draft-20.md) (39 lines): His words:
<!-- md-split:end -->