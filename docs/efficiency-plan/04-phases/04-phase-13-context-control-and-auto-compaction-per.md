### Phase 13: context control and auto compaction per provider and model

- Settings, resolved per request from defaults, then the provider entry, then the model entry (phase 17A layering; until then `config.json`):

```json
"compaction": {
  "auto": true,
  "trigger": "50%",
  "maxTokens": 500000,
  "reserve": 16000,
  "model": null,
  "effort": "low",
  "instructions": null
}
```

  Compaction starts at whichever bound the context reaches first: `trigger` (a percent of the window or a token count such as `"150k"`), `maxTokens`, or the safety bound `window - reserve - max output
  of the request`. Defaults decided by the owner 2026-11-12 (G2): 50% of the window, capped at 500,000 tokens, so a 1M model compacts at 500,000 and a 200K model at 100,000. Example overrides:
  `"models": {"claude-haiku-4-5": {"compaction": {"trigger": "70%"}}, "antigravity/*": {"compaction": {"maxTokens": 120000}}}`. Every step reads the whole context again (at a tenth of the input price
  when cached, at full price when not); `stats` shows the tokens read per step, so the bounds can be tuned per provider and model.
- When: after a step whose tool results are complete and before the next model call, and at turn start, when `context` of the last step is above the threshold. Never between a call and its result.
- How (simple compaction, the same on every provider): one extra request with the unchanged `system`, tools and messages plus one user message asking for the summary (task, decisions, files touched
  with paths, current state, next action, durable facts; no tool call). The prefix is read from the cache. `tool_choice` is not set (it would invalidate the message cache); a summary request that
  returns a tool call is retried once with the tool answered by an error. `compaction.model` may name a cheaper model, at the price of no cache hit.
- The new history is: a user message `[summary of the session so far] ...`; a synthetic `find_tools` call and result naming the tools found so far (so Claude gets its `tool_reference` blocks and
  Antigravity its declarations again); then, mid-turn, a user message `Continue the task.` No old thinking is sent.
- Log (trace version 4): event `compaction {turn, summary, loaded, before, after, usage, auto}`; `session::replay` starts at the last one; the full transcript stays readable in the views with a
  "compacted" divider.
- Overflow: a context-size error compacts once and retries the step instead of failing the turn.
- Manual: `/compact [instructions]` in the TUI and the GUI, `fast-harness compact <id>`.
- The "durable facts" part of the summary is appended to the session's memory note (phase 20).
- Later, measured first: Anthropic on-demand compaction for models whose `/v1/models` entry lists `capabilities.compaction`, to keep recent turns with their thinking.
- Tests: threshold arithmetic per model; a scripted session compacts at the threshold and its next request has the three-part history; resume after a compaction; overflow retry; found tools survive.

