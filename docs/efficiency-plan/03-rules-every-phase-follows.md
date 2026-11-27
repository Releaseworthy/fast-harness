## 3. Rules every phase follows

1. Frozen prefix: `system` and the tool list are rendered once per session, saved, and replayed. `messages` is append-only. Anything that changes goes to the tail.
2. Shrink before the first send, never after.
3. Lazy by index: a tool, MCP tool, skill, agent or memory note costs at most one name in the context until it is used.
4. Data, not code: an extension is a file under `~/.fast-harness/` or `<project>/.fast-harness/`; code runs as an external process speaking JSON on stdio. No plugin runtime inside the default binary
   and no new crate (D1); the UI plugin work the owner asked for (phase 21) keeps the default binaries unchanged.
5. One path that works on every provider first; a provider-only shortcut later, behind a capability flag, after it is measured.
6. Every phase ships its counter and its test, and stays inside the budgets: `fast-harness.exe` at most 8 MB, harness time at most 3 ms per step at 200 steps, TUI idle private memory at most 8 MB,
   zero work at start for an extension kind that has no files. GUI (owner, 2026-11-12: "size của file exe không quan trọng bằng goal là harness gui chạy nhẹ tài nguyên ram,cpu,gpu"): the budgets are
   RAM, CPU and GPU use, measured idle and in use (`docs/perf.md`) and held from phase to phase; `fast-harness-gui.exe` size is secondary (a few hundred KB for a feature, up to 600 KB, is acceptable).

Each phase is one fresh session of at most 60 steps: read `PLAN.md`, `AGENTS.md` and its section here; end with `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`,
`cargo test --workspace`, the `PLAN.md` rows, one commit.

Order: 10, 11, 12, 13, 14, 15, 17A, 19, 17B, 21A, 18, 16, 20, 21B, 21C. Phases 10 to 13 give most of the token saving.

