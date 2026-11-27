### Phase 17B: hooks and keys

- `hooks.json`: events `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `PreCompact`, `Stop`, `SubagentStop`; each entry `{"match": "<tool name pattern>", "command", "timeoutMs"}`. The
  event goes in as JSON on stdin; the answer may be `{"decision": "block", "reason"}`, `{"arguments": {...}}` (PreToolUse), `{"output": "..."}` (PostToolUse, for a user's own output filter),
  `{"context": "..."}` (added as a context update), `{"continue": "..."}` (Stop). No hook file, no process spawned.
- `keys.json`: every TUI and GUI action by name with its key.

