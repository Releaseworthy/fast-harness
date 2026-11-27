# AGENTS.md

Rules for anyone (human or agent) changing this repo. Read `ARCHITECTURE.md` first (the current state), then the decision file of the area you touch (`docs/decisions/Dnn.md`, index in `PLAN.md`).
Each section keeps one line per rule a reader must not miss; the full wording sits in the linked file.

## Build and checks: docs/agents/checks.md

- Windows: run commands with PowerShell (`pwsh`).
- Every change ends green: `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`.
- Request body, find tool, compaction or subagent changes and every release tag also pass `pwsh scripts/live-smoke.ps1`,
  after `cargo build -p fast-harness`; network tests are `#[ignore]` and run by hand.

## Code: docs/agents/code.md

- Functions and methods at most 50 lines, files under 500; only crates in `[workspace.dependencies]` (a new one needs the maintainer's OK).
- Layering in `crates/fast-harness-core/src/lib.rs`; OS code only under `platform/`, every `unsafe` with `// SAFETY:`.
- Home-folder files only through `store::write_atomic` or `store::update`, never `fs::write` (PLAN.md D55).
- Contracts (`http::Transport`, `llm::Provider`, `tools::Tool`, `auth::AuthSource`, `events::AgentEvent`, `platform`) change with every user.
- No panics on network, file or model input; secrets never in code, tests, fixtures, logs, traces or wire capture.
- `docs/formats.md` changes only with a version bump; a decision is `docs/decisions/Dnn.md` plus its `PLAN.md` line.

## Tests: docs/agents/tests.md

- Model calls through `http::ScriptedTransport`; every bug fix comes with a test that failed before it.
- Tests that need all tools build `Registry::new()`: every tool but `find_tools` is deferred (D30).

## Pitfalls: docs/agents/pitfalls.md

- GUI, TUI glyph, colour, Slint, window and icon rules and pitfalls: docs/pitfalls-gui.md, read before touching crates/fast-harness-gui, the TUI or a colour
- Context, cache, compaction, subagent, steering and extension work follows docs/efficiency-plan.md (frozen prefix, append-only messages).
- Never share one `CARGO_TARGET_DIR` between worktrees; never take two `RuntimeHost::runtime()` guards in one statement.
- Thinking goes back unchanged and only to the model that made it; never drop, shorten or reorder earlier messages.
- Tool calls of one step run by effect (PLAN.md D54); `AgentEvent::ToolProgress` is live only (PLAN.md D58).
- Google Antigravity lives on branch `antigravity` at a143cfa, not on main (PLAN.md D53).
