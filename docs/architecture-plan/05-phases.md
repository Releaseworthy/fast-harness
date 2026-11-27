## 5. Phases

One fresh session per phase, each ending green (`fmt`, `clippy`, `test`, and `scripts/live-smoke.ps1` where AGENTS.md asks for it) and committed. Order: defects, then what a public tag would freeze,
then the UI stalls, then the rest.

- Phase 22; Content: Tool run order by effect; `write` and `edit` through temp file and rename in the same folder; `run_tools` and `execute` under 50 lines; Gate: G5; Proof it is done:
  `parallel_edits` passes un-ignored; a new test: `write` then `shell` reading it in one step; live smoke
- Phase 23; Content: `store` module (atomic write, versioned read, lock); accounts refresh and save inside the lock with a re-read; save errors reach the user; session lock with `create_new`; Gate:
  G6; Proof it is done: Two-process test: 2 children refresh and add accounts on one home, no token or account lost; two `Held::take` on one log, one wins
- Phase 24; Content: Contract hardening: `#[non_exhaustive]`, constructors, `ToolCtx` progress, `ToolOutput` parts, `api` check in `plugins.toml`; shell output streams to the views; Gate: G9; Proof it
  is done: The plugin template builds unchanged except constructors; a test adds a field behind the constructor without touching the template
- Phase 25; Content: TUI on `service::Service`, then the GUI; the panic guard in the service; pickers, model fetch and state words in `app`; Gate: G7; Proof it is done: The front end turn threads are
  gone; a panicking scripted tool turn ends `Failed` in TUI, GUI and `serve`; real terminal and real window pass
- Phase 26; Content: Session index; lists on a worker; one-pass resume; the reader skips a damaged middle line with a note; Gate: G10; Proof it is done: The section 2 D1 timings again: 200 logs of 1
  MB under 50 ms warm; a log with a bad middle line opens
- Phase 27; Content: Registries become values: a `Catalog` owned by `Runtime` (custom providers, live models), children dropped when their session closes; Gate: none; Proof it is done: Two runtimes
  with different providers in one test process do not see each other's
- Phase 28; Content: Event model: transcript parity test, then typed `trace::Record`; Gate: G8; Proof it is done: One table drives live and replay; no `data["..."]` outside `trace/`
- Phase 29; Content: Extension surface: `version` in every extension file (absent reads as 1), one shared loader and name rule, `enabled` for every kind, `fast-harness ext list --json`, a
  `PreModelRequest` hook, a total hook budget, MCP HTTP session expiry, G12; Gate: G12; Proof it is done: `ext list --json` shows each loaded file with its source; a hook test rewrites one request
- Phase 30; Content: Guard rails: a test for the layering (every module in a layer), a test for the size limits with today's exceptions listed and shrinking, CI runs both; the PLAN.md split; Gate:
  G14; Proof it is done: Both tests in `cargo test`; `ARCHITECTURE.md` under 12 KB
- Phase 31; Content: New abilities, each its own yes or no: cancel of a silent stream (D5), background shell jobs and an undo of a turn's file changes (A5), image input (A4), approvals (G11), the Unix
  backend (G13); Gate: per item; Proof it is done: per item

Phases 22 and 23 touch no format and no contract and can start as soon as G5 and G6 are answered. Phase 24 should land before any public tag; phase 28 c only with it.

