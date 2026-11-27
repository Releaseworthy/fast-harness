## 4. Gates: the owner chooses

Each gate: the options, what each costs, and a recommendation. The recommendation is not a decision.

Owner decisions (2026-11-12, chosen from the options below):

| Gate | Decision | His choice |
|---|---|---|
| G5 | b: tool calls run by effect | "By effect" |
| G6 | a: one `store` module with a lock, no format change | "One store module with a lock" |
| G9 | b and c: harden the plugin API now and call it unstable for 0.x (phase 24) | "Harden now and call it unstable for 0.x" |
| Start | phases 22 and 23, one fresh session each | "Phases 22 and 23" |
| G7 | a: the TUI, then the GUI, on `service::Service` (phase 25) | 2026-11-13, to the advice below: "làm tiếp mấy cái mày recomend đi" |
| G8 | a and b, not c: the parity test, then typed `trace::Record` (phase 28) | the same words |
| G10 | a: `sessions/<slug>/index.json`, lists on a worker, one-pass resume (phase 26) | the same words |
| G11 | b: opt-in `approvals`, default `off`, after G7 | the same words |
| G12 | b: an untrusted project supplies nothing, `AGENTS.md` included (phase 29) | the same words |
| G13 | a: v0.1 is Windows only, the Unix backend after the first tag | the same words |
| G14 | b: `ARCHITECTURE.md`, `docs/decisions/`, a short `PLAN.md` (phase 30, done first) | the same words |

No gate is open. Phase 27 (registries become values) has no gate and was not part of the advice: it waits for the owner's word.

Advice after phase 24 (2026-11-13; it replaces the recommendation lines below where they differ; the owner took it as written on 2026-11-13):

- Order: G14 first (phase 30's PLAN.md split: no behaviour change, and every later session stops reading 88.8 KB first), then G7, G10, G8, G12 with phase 29, G11 after G7 and before the tag, G13 after
  the tag.
- G8: a and b; not c. With G9 the plugin API is unstable for every 0.x release and `AgentEvent` is `#[non_exhaustive]`, so c is no longer tied to the tag, and it would rewrite the live path of both
  UIs right after G7 rewires them. Take c up again only if the parity test of a keeps finding differences.
- G7 a, G10 a, G11 b (default `off`), G12 b, G13 a, G14 b: as recommended below.

**G5. How the tool calls of one step run (A1, A2).**
- a. A lock per path inside `write` and `edit`. Smallest change; edits all land, but `write` then `shell` still race and plugins' tools are not covered.
- b. Each tool declares its effect (`Read`, `Write`, `Run`). Calls with `Read` run in parallel; the others run one at a time in call order, after the reads before them. Costs a `Tool` method (default
  `Run`, so an unknown tool is safe) and a rewrite of `execute`.
- c. Everything in call order. Simplest and always right; a step with five `read` or `grep` calls takes the sum instead of the longest.
- Recommended: **b**. It fixes both races, keeps parallel reads, and the same effect word is what an approval mode (G11) or a read-only plan mode needs later.

**G6. Files shared by several processes (B1 to B5).**
- a. One `store` module: `write_atomic` (unique temp name, `sync_all`, rename), `read_versioned` with a stated policy per caller, and `locked(path, || ...)` (a lock file made with `create_new`, stale
  by the process start time) around every read-change-write, which re-reads inside the lock. The nine writers move to it.
- b. As a, plus one file per account secret, so a refresh never rewrites other accounts. A format change (accounts version 4).
- c. One process owns the files and the others ask it. Rejected before: no daemon.
- Recommended: **a** now; b only if a still shows collisions.

**G7. One turn runner for every front end (C1, C2, C4, C5).**
- a. The GUI and the TUI call `service::Service` in process: `open`, `start(sink, done)`, `send`, `cancel`. What they have and it lacks (parked runs, queued texts shown as chips, the panic guard)
  moves into it. `serve`, `-p --json`, the GUI and the TUI then share one path.
- b. Extract only the thread body (run, guard, leftover) into a small `agent::runner`; each front end keeps its session table.
- c. Leave it; fix the TUI panic alone.
- Recommended: **a**, in two chunks (TUI first, it is smaller). The four front end files that run turns today hold 864 lines (`gui/turn.rs` 292, `gui/runs.rs` 250, `tui/worker.rs` 204, `tui/steer.rs`
  118; how much of that goes is not known before the work), and the pickers, the model fetch and the state words get one home (`app`). It touches both UIs, so each chunk ends with a real-window or
  real-terminal pass.

**G8. One event model (C3).**
- a. Keep both; add one test table that feeds the same scripted turn to `apply` and to `from_trace` and compares the transcripts.
- b. Typed log records: `trace::Record` (an enum with serde, one variant per event type) replaces `data["key"]` readers; the writer takes a `Record`. No format change.
- c. b, then one reducer: the agent sends `Logged(Record)` after writing it plus the stream deltas, and `Transcript` applies records live and on replay with the same function. `from_trace` and half of
  `apply` go; `service/json.rs` and `acp.rs` map records instead of events. This changes `AgentEvent`, so it must come with E1.
- Recommended: **a now, b next, c only before the public tag** if E1 is taken; c after the tag is a plugin break.

