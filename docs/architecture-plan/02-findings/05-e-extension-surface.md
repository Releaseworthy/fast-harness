### E. Extension surface

- # E1; Finding: `ext::v1` re-exports `Tool`, `ToolCtx`, `ToolOutput`, `Provider`, `ChatRequest`, `Completion`, `Delta`, `AgentEvent` as they are. No type is `#[non_exhaustive]`: a new field or
  variant breaks every plugin.; Evidence: **[read]** `ext/v1.rs:6-12`; no `#[non_exhaustive]` in `crates/`; Sev: H before a public tag
- # E2; Finding: `AGENTS.md` (root to cwd, and nested) loads without the trust check every other project file gets. It is text, but it steers a session that has `shell` and no approval step.;
  Evidence: **[read]** `agent/prompt.rs:121-143`, `agent/nested.rs`; compare `config/layers.rs:87-93`; Sev: M
- # E3; Finding: No hook sees or changes a model request: seven events, none before the provider call.; Evidence: **[read]** `tools/hooks.rs:22-40`; Sev: M
- # E4; Finding: Five loaders repeat read, parse, replace, skip; the name rule exists three times. Reporting is shared.; Evidence: **[read]** `tools/hooks.rs:114-131`, `tools/mcp/config.rs:130-166`,
  `panels/file.rs:61-105`, `keys/load.rs:111-153`, `llm/custom.rs:121-146`, `config/index.rs:252-263`; Sev: L
- # E5; Finding: Only tool files (`disabled`) and MCP servers (`enabled`) have an off switch; `doctor` lists what loaded, but nothing prints it as JSON.; Evidence: **[read]** `config/index.rs:224`,
  `tools/mcp/config.rs:186`; Sev: L
- # E6; Finding: Hooks run one after another with 60 s each and no total limit. The order is needed (a hook sees the earlier one's rewrite); the missing part is the limit.; Evidence: **[read]**
  `agent/hooks.rs:67-76`, `tools/hooks.rs:18`; Sev: L
- # E7; Finding: An MCP HTTP server is never seen dead (`alive` returns `true`), so an expired session id is reused.; Evidence: **[read]** `tools/mcp/http.rs:195-197`; Sev: L

