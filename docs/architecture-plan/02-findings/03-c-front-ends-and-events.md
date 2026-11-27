### C. Front ends and events

- # C1; Finding: Three turn runners: `service/turn.rs` (`Service::start` with a sink and a done call), `fast-harness-gui/src/turn.rs` + `runs.rs`, `fast-harness/src/tui/worker.rs` + `steer.rs`. The
  GUI and TUI never import `service`, though its module text says the GUI reuses it.; Evidence: **[read]** `service/mod.rs:1-5`; no `service::` in the GUI crate or `tui/`; Sev: M
- # C2; Finding: Only the GUI guards a panicking turn thread. In the TUI the turn stays "running" for good; in `serve` the session stays busy.; Evidence: **[read]** `catch_unwind` only at
  `gui/turn.rs:212` and `agent/tool_run.rs:213`; `tui/worker.rs:43-58`; Sev: M
- # C3; Finding: The same event is written twice by hand at every site (a trace call, then an `AgentEvent`), and a transcript has two builders that must agree: `Transcript::apply` (live) and
  `Transcript::from_trace` (replay). Log readers reach into `data["key"]` by string in at least six files (`trace/detail.rs`, `trace/report.rs`, `session.rs`, `session/unfinished.rs`,
  `agent/conversation.rs`, `view/replay.rs`).; Evidence: **[read]** `agent/call.rs:114-146,264-273`, `view/mod.rs:183-235`, `view/replay.rs:39-110`; Sev: M
- # C4; Finding: UI thread I/O in the GUI: the sidebar parses every log of every expanded workspace at each turn start and end; opening a session parses its log four times; the Trace page rereads the
  whole log after each turn. The TUI lists sessions and reads the trace in a key handler.; Evidence: **[read]** `gui/workspaces.rs:60-95` called from `gui/turn.rs:192,305`; `gui/app.rs:170-184`;
  `gui/trace_rows.rs:167-195`; `tui/app.rs:353,362`; Sev: M
- # C5; Finding: Copies that belong in core: model and effort picker lists, the model fetch thread, steer and queue merge, state words, footer parts, token and countdown formats.; Evidence: **[read]**
  `tui/picker.rs:63-110` and `gui/pickers.rs:15-42`; `tui/steer.rs:68-130` and `gui/runs.rs:83-157`; `gui/app.rs:187-209` and `tui/draw.rs:29-43`; Sev: L
- # C6; Finding: Every session's events go to the open panel, also those of a parked session.; Evidence: **[read]** `gui/turn.rs:242`; Sev: L
- # C7; Finding: Each GUI row keeps its text three times (`text`, `shown`, styled `body`); a Trace row keeps `body`, `preview` and `copy`. RAM per row was not measured.; Evidence: **[read]**
  `gui/rows.rs:23-36`, `gui/trace_rows.rs:119-138`; Sev: L
- # C8; Finding: CLI: a new subcommand changes four places (`USAGE`, `Command`, `parse`, `main`); `parse` is 97 lines; every flag is accepted by every command.; Evidence: **[read]**
  `fast-harness/src/args.rs:7-79,325-409`, `main.rs:24-78`; Sev: L

