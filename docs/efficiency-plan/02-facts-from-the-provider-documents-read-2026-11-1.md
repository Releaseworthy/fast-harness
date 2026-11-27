## 2. Facts from the provider documents (read 2026-11-12)

- Preserved thinking (Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable and Mythos 5.x): a thinking block stays valid only while `system`, `tools` and every earlier message are unchanged. An edit gives a 400 or
  a dropped block; `drop_block` is called a stopgap with an output-token cost. A resumed session must replay what was sent, not render it again. Changing context goes into the newest turn or a `role:
  "system"` message. [preserved-thinking](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking)
- "Shorten a tool result before you first send it, not after": clearing old results on the client is a prefix edit. Same page.
- Client compaction that is recommended: summarize the whole session into one user message and send no old thinking ("simple compaction"). Keeping recent turns with their thinking needs the server
  (`compact-2026-09-04`). [compaction](https://platform.claude.com/docs/en/build-with-claude/compaction), [on demand](https://platform.claude.com/docs/en/build-with-claude/compaction-on-demand)
- The size of the next request is `input_tokens + cache_read_input_tokens + cache_creation_input_tokens + output_tokens` of the last response: no tokenizer is needed. Same page.
- Cache: hierarchy `tools`, `system`, `messages`; at most 4 breakpoints, free; lookback 20 positions; a 1 hour entry must come before 5 minute entries; `tool_choice` changes invalidate the message
  cache; a 5 minute write costs 1.25 times the input price, a 1 hour write 2 times, a read 0.1 times on most models; the minimum cacheable prefix is 512 tokens on Opus 5 and 5.5, Sonnet 5.5 and Haiku
  5.5, and 1,024 on Sonnet 5. [prompt-caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- Tool search: "Standard tool calling is a better fit when you have fewer than 10 tools"; "Keep your 3 to 5 most frequently used tools non-deferred".
  [tool-search-tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)
- MCP 2026-07-28: stateless, no `initialize` handshake, `server/discover`, and `tools/list` results carry `ttlMs` and `cacheScope`, so a client may cache the tool list.
  [changelog](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/changelog.mdx)
- Agent Skills: `name` up to 64 characters and `description` up to 1024 load at start (about 100 tokens each), the `SKILL.md` body loads when used.
  [specification](https://agentskills.io/specification)
- Claude Code: subagents nest three layers by default; nested and path-scoped instruction files load when a tool touches their folder; in `auto` mode MCP tools defer once their definitions reach 10%
  of the window. [sub-agents](https://code.claude.com/docs/en/sub-agents), [context-window](https://code.claude.com/docs/en/context-window), [mcp](https://code.claude.com/docs/en/mcp)
- Pi: steering and follow-up queues over an RPC mode; auto compaction at `contextWindow - reserveTokens` (16,384) keeping 20,000 recent tokens. [rpc-commands](https://pi.dev/docs/latest/rpc-commands),
  [compaction](https://pi.dev/docs/latest/compaction)
- Agent Client Protocol v2: JSON-RPC with `session/new`, `session/resume`, `session/prompt`, `session/cancel`, `session/update`. [overview](https://agentclientprotocol.com/protocol/v2/overview)
- Slint: the `slint-interpreter` crate (1.18.1 on crates.io, the version of `slint` in `Cargo.toml`) loads a `.slint` file at runtime (`Compiler::build_from_path`); the `live-preview` feature reloads
  `.slint` files in a running application with the Rust logic connected, and is documented as a debugging and development feature.
  [slint_interpreter](https://docs.rs/slint-interpreter/latest/slint_interpreter), [live preview](https://docs.slint.dev/latest/docs/slint/guide/tooling/live-preview)
- GitHub Actions: standard GitHub-hosted runners are free in public repositories; a workflow can call a reusable workflow of another repository (`uses: owner/repo/.github/workflows/file.yml@ref`).
  [billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions), [reuse workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)

Unverified: every Anthropic beta above on a subscription (OAuth) account (no Claude account on the review machine); whether Antigravity caches implicitly and what its key is; Gemini minimum cache
sizes (from an earlier subagent report, not read here).

