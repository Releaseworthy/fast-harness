# Architecture review and improvement plan (phases 22 to 31)

Written 2026-11-12 at 8ad9053 for the owner's request "review kĩ kiến trúc fast-harness, lên plan improve đi, cải tiến được gì nữa không". It follows `docs/efficiency-plan.md` (phases 10 to 21, done)
and the release review of the same day. Nothing here is decided: section 4 lists the gates the owner chooses, and a phase starts only after its gate.

How each fact is known: **[run]** a test or a command run for this review, **[measured]** a timing taken for it, **[read]** the cited lines were read, nothing was run. Unix behaviour was only read.

- State: phases 22 to 31 done on 2026-11-12 and 2026-11-13, open items listed after the table in [05-phases-2.md](architecture-plan/05-phases-2.md).
- Not started: the Unix backend (G13 a: after the first tag).

<!-- md-split:begin -->
- [1. Verdict](architecture-plan/01-verdict.md) (17 lines): The base is sound and stays: the module layering holds (one upward import found in the core's `src`), the...
- [2. Findings](architecture-plan/02-findings.md) (12 lines): Severity: H data loss or a broken promise, M wrong or slow under real use, L small.
- [3. Rules every phase follows](architecture-plan/03-rules-every-phase-follows.md) (9 lines): The rules of `docs/efficiency-plan.md` section 3 stay: frozen prefix, append-only messages, results
  shrink...
- [4. Gates: the owner chooses](architecture-plan/04-gates-the-owner-chooses.md) (60 lines): Each gate: the options, what each costs, and a recommendation. The recommendation is not a decision.
- [4. Gates: the owner chooses (part 2)](architecture-plan/04-gates-the-owner-chooses-2.md) (37 lines)
- [5. Phases](architecture-plan/05-phases.md) (27 lines): One fresh session per phase, each ending green (`fmt`, `clippy`, `test`, and `scripts/live-smoke.ps1`...
- [5. Phases (part 2)](architecture-plan/05-phases-2.md) (29 lines)
- [5. Phases (part 3)](architecture-plan/05-phases-3.md) (34 lines)
- [5. Phases (part 4)](architecture-plan/05-phases-4.md) (29 lines)
- [6. Not proposed, with the reason](architecture-plan/06-not-proposed-with-the-reason.md) (8 lines): An async runtime: threads and blocking I/O serve every case above; D5 needs one helper thread per
  call at...
<!-- md-split:end -->