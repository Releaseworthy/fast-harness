Found by CI, not locally: on the Windows runner `fs::read` answered "Access is denied" while other threads replaced the file by rename (runs 43266120877 and 43267804839). Every reader of a file
written through `store::write_atomic` now reads through `store::read` or `store::read_to_string`, which try again for up to 2 s.

Phase 24 (2026-11-13), three chunks, each with `fmt`, `clippy` and the tests re-run by the parent:

- 76ce350, D57: every struct with public fields and every enum reachable through `ext::v1` is `#[non_exhaustive]` (counted at 65a6ed6: 19 structs and 15 enums; `ToolOutput` has private fields
  instead), with constructors, and `v1` re-exports all of them; `api = 1` in the plugin list (absent reads as 1, another value fails `build.rs` and `apply-plugins.ts`); `docs/plugins.md` "Stability".
  599 passed, 0 failed, 9 ignored; the template built as a path plugin.
- 6aae0c9, D58: `ToolCtx::progress`, `AgentEvent::ToolProgress { id, chunk }` (live only: not in the trace, not in a message), `shell` output as it arrives (one event per 100 ms at most, 16 KB at
  most, whole characters), `ToolOutput` fields private behind accessors and holding `Part` values. 608 passed. `scripts/live-smoke.ps1` 6 of 6. A live `-p --json` turn printed `tool_progress` lines
  (`one`, `two`, `three`) before the `tool_result`.
- 65a6ed6, D58: the running tool's tail (8 lines of 256 bytes, escape sequences stripped) under its row in the TUI and the GUI, gone at the result; a finished call equals its replay. 618 passed. Real
  window: `one`, `two` under the running shell card, then the result. GUI numbers in `docs/perf.md` "Phase 24C": idle unchanged (private working set 18.2 MB, 31.2 ms of CPU in 30 s), a 2.25 MB flood
  within the noise of two runs each.
- The template repository (`Releaseworthy/fast-harness-plugin-template`, which builds against `main`) follows at e18855f.

Open from phase 24:
- No real terminal pass of the TUI: the repo has nothing that drives a real terminal. The TUI tail is covered by a render test only.
- Only `shell` coalesces. `ctx.progress` itself has no limit: a plugin tool that calls it in a tight loop fills an unbounded channel until its call ends.
- The fields of an enum variant are fixed (variants are not `#[non_exhaustive]`): new data comes as a new variant.
- ACP shows the newest chunk only (a tool call update replaces its content). `shell` output of the last 100 ms before the end is not sent as progress (the result follows at once).
- `scripts/apply-plugins.ts` has no tests; its `api` check was run by hand.
- The front end crates match the `v1` enums with a wildcard arm where they match at all: a new `AgentEvent` is ignored there until handled, not a compile error.

Closed on 2026-11-13 after that list was written (chunks by DeepSeek reviewed by Opus high in 82a4857, later chunks by Opus high):
- D64: an allowed decision is traced (`tool/approval`, trace version 11, 5993191) with a parity case; tests for an approval after a hook rewrite and for a subagent's request (17ce130); a call the gate
  kept shows a neutral "not run" pill, not "failed" (f5c95e3); a child's approval stays out of the parent view (82a4857); the focus fix and the "not run" pill seen in the real window, live and on
  replay.
- D60: opening a session reads its log on a worker in the GUI (fb5e4ba) and the TUI (125eef3), 0.017 ms on the UI thread for the 10 MB log (42.2 ms before, same run); review fixes for the shown or a
  parked session, loading after a cancel and resume while loading (82a4857); the loading line drawn over the rows still shown (1612abc); a session switch no longer stops the transcript following
  (c4e0d9d); all seen in the real window.
- D59: one model and effort picker list and model fetch in `app::pickers` (62337e2); `-p` runs through the service (33eabaa); Stop stays enabled while another session opens (28fbcce); live smoke 6
  of 6.

