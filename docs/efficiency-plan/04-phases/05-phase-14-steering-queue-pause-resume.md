### Phase 14: steering, queue, pause, resume

- `run_turn` takes an `Inbox` (a channel receiver) next to the cancel flag. Inputs: `Steer(text)`, `FollowUp(text)`, `Pause`.
- `Steer`: read at the step boundary; the text is added as a text block after the tool results of that step (Claude: same user message; Antigravity: same `user` content). Running tools are not
  aborted. Traced as `user/message` with `kind: "steer"`. Not checked in this review: that Claude accepts a text block after `tool_result` blocks in one user message; read the tool-use page and add a
  golden test first.
- `FollowUp`: when the turn would end, a new turn starts with it.
- `Pause`: the current step finishes its tools, the model is not called again, the outcome is `Paused`. `Agent::resume_turn` continues a history that ends with tool results without adding a user
  message. A turn without `turn/end` in the log (a crash or a kill) is offered as "Resume".
- Cancel stays as it is. A cancelled turn can also be resumed: the repaired "interrupted" results are already valid history.
- GUI and TUI: Enter while busy steers, Alt+Enter queues, a Pause button next to Stop; queued texts show as chips that can be removed.
- GUI: running turns are kept per session id, so several sessions run at once; the sidebar marks running, paused and interrupted sessions.
- Tests: scripted transport with a steer between steps, a follow-up, pause then resume, crash resume.

