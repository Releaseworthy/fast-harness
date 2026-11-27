### Phase 16: sessions as a service

- `fast-harness -p --json`: the events of the turn as JSON lines.
- `fast-harness serve --stdio`: JSON-RPC 2.0 with the Agent Client Protocol v2 names where they exist: `initialize`, `session/new`, `session/resume`, `session/list`, `session/prompt`,
  `session/cancel`, `session/close`, `session/set_config_option`, `session/update`; our additions under `_fh/`: `steer`, `follow_up`, `pause`, `compact`, `stats`. Any other program, or another UI,
  drives Fast Harness through it.
- Coordination without a daemon: each session has `<id>.lock` (the process that runs it) and `<id>.inbox.jsonl`. `fast-harness send <id> <text> [--steer|--queue] [--wait]` appends to the inbox; a
  running turn reads it at step boundaries (one file size check per step); when nobody runs the session, `send` runs the turn itself. Also `fast-harness ps`, `stop <id>`, `pause <id>`, `wait <id>`,
  `tail <id>`, `start --model M --cwd D <prompt>` (a detached worker).
- The same for the model, as deferred tools: `sessions_list`, `session_start`, `session_send`, `session_read` (the last answer, within the budget), `session_stop`.

