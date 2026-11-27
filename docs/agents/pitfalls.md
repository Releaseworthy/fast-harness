# Pitfalls

Moved verbatim from `AGENTS.md`, which keeps one line per pitfall a reader must not miss. GUI, TUI and colour pitfalls: `docs/pitfalls-gui.md`.

## Build and git

- Two branches that add crates both touch Cargo.lock: on conflict take one side, run cargo metadata, commit, then build with --locked.
- The ring crate (rustls) needs the MSVC C compiler.
- Never share one `CARGO_TARGET_DIR` between worktrees of this repo: cargo gives the members the same unit hash everywhere and judges freshness by file times, so a build silently tested another
  worktree's core (2026-11-12). One target per worktree; touch a source copied with `Copy-Item`.
- A cross-crate literal migration: list every site with one regex and fix all before the first `cargo check` (it stops per crate).
- A CRLF working copy shows as `i/lf w/crlf` in `git ls-files --eol`: the commit is fine and `git checkout` of the file rewrites the tree.

## Providers, context and tools

- Wire capture (off by default, `"wire": true` or `FAST_HARNESS_WIRE=1`) stores every request body: its size grows with the square of the step count.
- Google Antigravity (provider, Google accounts, OAuth client, quota, its pitfalls and live test) lives on branch `antigravity` at a143cfa, not on main: PLAN.md D53 says how to bring it back.
- Thinking and thought signatures go back only to the model that made them (`Message.model`, trace version 3): Anthropic drops foreign thinking.
- Context, cache, compaction, subagent, steering and extension work follows docs/efficiency-plan.md: the system prompt and tool list are frozen per session, messages are append-only, tool results
  shrink before the first send (never after).
- Tool calls of one step run by effect (PLAN.md D54): a new tool that only reads declares `Effect::Read` and runs alongside other reads; anything else stays serial, in call order.
- Claude 5.x thinking blocks go back unchanged and bind to the prefix: never drop, shorten or reorder earlier messages on the client.
- `AgentEvent::ToolProgress` is live only (PLAN.md D58): never in the trace or a message; a view keeps a bounded tail and drops it at the result.

## Rust and the plugin API

- Never take two `RuntimeHost::runtime()` guards in one statement: temporaries live to its end and the mutex deadlocks.
- Reachability is not struct fields: `ext::v1` also reaches `HttpRequest`, `HttpHead`, `HttpError`, `Flow`, `HttpErrorKind` and `ToolSession` through `Transport` and `ToolCtx`, so walk trait method
  signatures before listing the types a rule must cover.
- `#[non_exhaustive]` still allows `Default` plus field assignment: add setters only where outside code needs them.
