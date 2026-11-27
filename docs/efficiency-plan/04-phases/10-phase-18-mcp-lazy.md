### Phase 18: MCP, lazy

- `mcp.json`: `{"servers": {"<name>": {"command", "args", "env"} or {"url", "headers"}, "enabled", "alwaysLoad": false}}`. Own client over stdio and HTTP, no new crate: protocol 2026-07-28 first
  (`server/discover`, stateless requests), the `initialize` handshake for older servers.
- No server starts with a session. The tool index comes from `mcp-cache/<server>.json` (the last `tools/list`, kept for its `ttlMs`, refreshed by `fast-harness mcp refresh` or when a tool of the
  server is used). A server starts on the first call of one of its tools and stops after 10 idle minutes.
- Names `mcp__<server>__<tool>`; descriptions cut to 1 KB; results use the phase 12 budget.
- Wire: up to 64 tools or 64 KB of definitions ride as deferred tools (Claude) or join after a find (others). Past that cap a server's tools are reached through two deferred tools,
  `mcp_describe(name)` and `mcp_call(name, arguments)`, so the tool list stays the same size on every provider.

