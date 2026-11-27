### Status

- Phase 22; State: done 2026-11-12; Commits: 9f12d48; Decision: PLAN.md D54
- Phase 23; State: done 2026-11-13; Commits: 875f10b (store module, writers, session lock), b536da2 (lock errors at once), 79efd48 (accounts), 27bc979 and da69164 (reads and renames retried on
  Windows); Decision: PLAN.md D55, D56
- Phase 24; State: done 2026-11-13; Commits: 76ce350 (types, constructors, `api`), 6aae0c9 (progress, output parts, shell output live), 65a6ed6 (the tail in both views); Decision: PLAN.md D57, D58
- Phase 30; State: done 2026-11-13; Commits: 9f314df (PLAN.md split, README), d610cb3 (guard-rail tests); Decision: docs/decisions/, ARCHITECTURE.md
- Phase 25; State: done 2026-11-13; Commits: b6d3aae (service guard, queue, TUI), 3e1ec2f (GUI, pickers and state words in app); Decision: docs/decisions/D59.md
- Phase 26; State: done 2026-11-13; Commits: 50e1c80 (index, one-pass resume, damaged line), ae31d39 (lists and trace off the UI threads); Decision: docs/decisions/D60.md
- Phase 28; State: done 2026-11-13 (a and b; c not taken). Inside `trace/`, `detail.rs` and `report.rs` still read `data` by key, which the rule allows; Commits: 3df3752 (parity table), c0055ba and
  a73a7b6 (`Record`, writer, byte proof, first readers), d433f9e to f4622af (the other readers), and the guard-rail commit after them; Decision: docs/decisions/D61.md
- Phase 31 (G11); State: done 2026-11-13; Commits: e0bef02 (core, service, serve, -p), 078c395 and 1e66f10 (TUI prompt, summary rule), 79f5554 (GUI prompt), 65ddc40 (real window pass); Decision:
  docs/decisions/D64.md
- Phase 31 (D5); State: done 2026-11-13; Stop on a held request ended the turn in the real window within 566 ms of the click script starting (release build of c017a25,
  out/fh-final/04-stop-2-566ms.png); Commits: c4d17ba (cancel flag on `HttpRequest`, call thread and socket shutdown in `net`, silent `ScriptedTransport`, model list 20 s); Decision:
  docs/decisions/D66.md
- Phase 29; State: done 2026-11-13; Commits: e4320c3 (G12), 17b2617 (one name rule, version, enabled, ext list), 8caec32 (PreModelRequest, hook budget, MCP expiry); Decision: docs/decisions/D62.md,
  D63.md
- Phase 27; State: done 2026-11-13; Commits: 5b3aac1 (`Catalog` owned by `Runtime`, live table shared with its Claude provider, children dropped on close), acdacb7 (the GUI reloads the project on a
  workspace switch); Decision: docs/decisions/D67.md
- Phase 31 (drafts); State: done 2026-11-13; Commits: 6db4ccf, 5f0ba96, 06d4696 (each session keeps its own draft, also the new session); Decision: docs/decisions/D65.md
- Phase 31 (jobs); State: done 2026-11-13; Commits: c0342d4 (core), 572eece (views), 293a81f, 7bf976c, c1104a3, 9efac3c (review fixes); Decision: docs/decisions/D68.md
- Phase 31 (undo); State: done 2026-11-13; Commits: 44d2763 (core, trace v12), a3bf1e9 (views), f16d8a1, 679b327 (review fixes); Decision: docs/decisions/D69.md
- Phase 31 (images); State: done 2026-11-13; Commits: 0e29165 (core, trace v13), 3da77b9 (TUI), b844c38, f463c64 (GUI), 106cfa7, aa2750b, 465cd70, c017a25 (review fixes); Decision:
  docs/decisions/D70.md

Checked for both: `fmt`, `clippy`, 590 tests passed, 0 failed, 9 ignored on Windows; CI green on Windows and Linux at da69164 (run 43269200480); `tests/parallel_edits.rs` passes un-ignored;
`fast-harness accounts` with the new binary reads the real store and rewrites nothing.

