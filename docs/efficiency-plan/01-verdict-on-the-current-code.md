## 1. Verdict on the current code

Note (2026-11-12, PLAN.md D53): Google Antigravity left main for branch `antigravity` (commit a143cfa). The Antigravity rows below describe that branch; E1 needs it.

- Area Harness overhead; State: Good; Evidence: 1.7 to 2.7 ms per step (`docs/perf.md`); `fast-harness.exe` release 6,687,744 bytes (built 2026-11-12 09:33)
- Area HTTP; State: Good; Evidence: one pooled `ureq` agent (`net.rs:22-48`)
- Area Tool calls of one step; State: Good; Evidence: parallel on scoped threads (`agent/tool_run.rs:94`)
- Area Claude cache breakpoints; State: Good; Evidence: system blocks, `find_tools`, last user block (`llm/anthropic/request.rs:138-185,266`); one moving breakpoint is enough because a run of
  `tool_use` or `tool_result` blocks counts as one of the 20 lookback positions
- Area Frozen prefix; State: Broken; Evidence: the system prompt is rendered again for every turn (`app.rs:149`, `agent/prompt.rs:34`) with `{date}`, the AGENTS.md files and the prompt files; a resume
  renders it again
- Area Context control; State: Missing; Evidence: history is append-only until the API answers 400; the context window is known (`models.rs:54`) and never used; no compaction
- Area Stop reasons; State: Partial; Evidence: `max_tokens` ends the turn as `Done` (`agent/turn.rs:139-143`); `pause_turn` and `model_context_window_exceeded` map to `Other`
  (`llm/anthropic/stream.rs:50-57`)
- Area Tool output size; State: Wasteful; Evidence: every result up to 32 KB, head and tail (`tools/mod.rs:62`); `read` 2000 lines, `grep` 200 matches, `glob` 200 paths; no spill file
- Area Lazy tools; State: Works, with a cost; Evidence: `find_tools` is the only loaded tool (D30); the seven deferred tools total 4,180 characters of JSON (the `request/header` of a session logged
  2026-11-11), and each session and each subagent spends one extra model step to load them
- Area Subagents; State: Minimal; Evidence: blocking, same model and effort as the parent, one level (`agent/subagent.rs:64`), no background, no tool preload; `AgentEvent::Subagent` is defined and
  never emitted
- Area Nested subagents; State: No; Evidence: the child registry is `tools::builtin()` without `subagent`
- Area Session coordination; State: No; Evidence: no control protocol, no session-to-session message; print mode is one turn of text; the GUI runs one turn per window (`fast-harness-gui/src/app.rs:32`
  `busy`)
- Area Stop; State: Yes; Evidence: cancel flag reaches the stream, the waits and the shell process tree
- Area Resume; State: Yes, with a flaw; Evidence: log replay and repair of dangling calls (`agent/conversation.rs:48,99`); the system prompt is not the one that was sent
- Area Pause, mid-run steering, queue; State: No; Evidence: `run_turn` takes one text (`agent/turn.rs:69`); the GUI refuses a send while busy (`fast-harness-gui/src/turn.rs:26`)
- Area MCP, skills, hooks, memory, self-improvement; State: None; Evidence: no match for these words in `crates/`
- Area User extension; State: Themes, system prompt, `config.json` only; Evidence: tools and providers are compiled in; `Anthropic::new(base_url)` exists and no setting reaches it
- Area Usage numbers; State: Partial; Evidence: input, output, cache read, cache write; no context percent, no cache hit rate, no 5 minute and 1 hour split, no cost
- Area Antigravity cache; State: Unknown; Evidence: all 12 recorded steps show cache read 0 at prompts of 1,142 to 3,454 tokens; `request.sessionId` is one id per process
  (`llm/antigravity/provider.rs:45`), shared by every session and subagent

Do not change: the breakpoint layout, thinking and signatures sent back unchanged, the `find_tools` wire shape for Claude, the retry and failover loop, the repair on resume.

