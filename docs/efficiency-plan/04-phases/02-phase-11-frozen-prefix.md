### Phase 11: frozen prefix

- `Conversation` holds `system: Option<String>`, set from `prompt::render` when the session is created and from the last `request/header` on resume (`conversation.rs:59-63` already reads it).
  `Runtime::agent` uses it; prompt files and AGENTS.md are read only for a new session.
- A change after that (the date passed midnight, an AGENTS.md or prompt file edited, the workspace override toggled) is appended once as a text block ahead of the next user text: `[context update]
  Today is 2026-11-13.` Tracked by comparing a hash kept in the session header events, so a resume does not repeat it. The GUI prompt editor says "applies to new sessions; running sessions get a
  note".
- The tool list is frozen the same way: the registry of a session is built once from the tool index of phase 17A and its names and schemas are replayed from the header on resume. A tool added later
  belongs to new sessions.
- Antigravity `sessionId` derives from the conversation id (E1 decides whether it matters; it costs nothing).
- `Managed` models keep `drop_block` until `stats --all` shows zero `prefix_binding_mismatch`; then the tests send `"error"`.
- Stop reasons: `MaxTokens` ends the turn as a new outcome `Truncated` with a visible note, and continues once automatically when the cut message holds a tool call with incomplete JSON;
  `model_context_window_exceeded` and a 400 or 413 "prompt is too long" go to phase 13's overflow path; `pause_turn` continues the turn.
- Cache TTL: `cacheTtl` is `"5m"`, `"1h"` or `"auto"` (replaces `cacheLong`, still read). `auto`: 1 hour on the system breakpoint always (it is shared by every session of the workspace), 1 hour on the
  message breakpoint in the TUI and the GUI, 5 minutes in print mode and subagents. Reason: a 1 hour write costs 0.75x more on each new token once; a 5 minute cache that expires during a pause costs
  1.15x of the whole history again. Decided by the owner 2026-11-12 (G3).
- Tests: `prefix_guard` passes across a date change, an AGENTS.md edit and a resume after a prompt file change; a Sonnet 5.5 golden resume sends the logged system text.

