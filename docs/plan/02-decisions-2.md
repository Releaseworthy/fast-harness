- D46 [Panels](../decisions/D46.md)
- D47 [MCP, lazy](../decisions/D47.md)
- D48 [Sessions as a service (JSON and ACP)](../decisions/D48.md)
- D49 [Session coordination](../decisions/D49.md)
- D50 [Memory and reflect](../decisions/D50.md)
- D51 [UI files](../decisions/D51.md)
- D52 [Native plugins and the build workflow](../decisions/D52.md)
- D53 [Antigravity moved to branch `antigravity`](../decisions/D53.md)
- D54 [Tool effects and run order](../decisions/D54.md)
- D55 [Shared files: store module and locks](../decisions/D55.md)
- D56 [Accounts under the store lock](../decisions/D56.md)
- D57 [Plugin API hardening: types](../decisions/D57.md)
- D58 [Tool progress and output parts](../decisions/D58.md)
- D59 [One turn runner](../decisions/D59.md)
- D60 [Session index](../decisions/D60.md)
- D61 [Typed trace records and the transcript parity table](../decisions/D61.md)
- D62 [An untrusted project supplies nothing](../decisions/D62.md)
- D63 [PreModelRequest hook, hook budget, MCP session expiry](../decisions/D63.md)
- D64 [Approvals](../decisions/D64.md)
- D65 [Each session keeps its own draft](../decisions/D65.md)
- D66 [Cancel of a silent stream](../decisions/D66.md)
- D67 [Registries become values](../decisions/D67.md)
- D68 [Background shell jobs](../decisions/D68.md)
- D69 [Undo of a turn's file changes](../decisions/D69.md)
- D70 [Image input (core, TUI views)](../decisions/D70.md)
- D71 [The Claude Code version follows the releases](../decisions/D71.md)
- D72 [GUI background jobs: a pill and a popover with the output](../decisions/D72.md)
- D73 [GUI chat step summaries](../decisions/D73.md): `chatDetail` summary (default) or full; each step folds into one line, a click opens it
- D74 [GUI subagents: a pill, a popover and a read-only child view](../decisions/D74.md)
- D75 [The window renders at a fixed scale on the vsync renderer](../decisions/D75.md)
- D76 [Settings and About are dialogs; Subagents and Jobs are tabs](../decisions/D76.md): modal dialogs over the window; the two popover triggers sit after Trace
- D77 [Turn navigator in the chat's right gutter, wider chat margins](../decisions/D77.md)
- D78 [Skia on Direct3D 12 by default, the software renderer as the CPU choice](../decisions/D78.md)
- D79 [Subagent sessions are full sessions](../decisions/D79.md): prompt, steer, pause and stop a child at any depth; children leave the sidebar; Back tab before Chat
- D80 [Subagent limits and UI scale in Settings, turn and step rails](../decisions/D80.md): `subagent.maxDepth` defaults to 1; scale 50 % to 400 % applied live
- D81: ask_user_question tool (deferred, Run, never gated) and one session popup over the composer for approvals and questions; docs/decisions/D81.md.
- D82 [Subagent models and model guide](../decisions/D82.md): `subagent.models` turns models off for children (all on by default; the tool's `model` enum lists the rest, a disabled one is a tool
  error), `subagent.guide` ends the tool description; both in Settings > Subagent models.
- D83 [Context diet without breaking the cache](../decisions/D83.md): no pruning of sent results or thinking; `context.readHeadBytes` 4 KB head for a read without a range, contained re-reads answer
  unchanged, grep-then-read prompt line
- D84 [Tighter cuts and a step budget](../decisions/D84.md): read cuts a line at 800 characters; shell keeps 25 head and 25 tail lines (D89); glob and grep show paths relative to a folder `path`;
  `context.stepOutputBytes` (16 KB) is shared by the calls of one step.
- D85 [The effort message stays where it was sent](../decisions/D85.md): the Claude per-message effort entry follows each user turn and is never moved, so earlier thinking keeps its prefix and the
  next turn reads the cache.
- D86 [Each user message keeps its effort](../decisions/D86.md): the Claude effort message after a user turn repeats the level that turn was first sent with, so an effort change no longer rewrites the
  history and its thinking.
- D87 [Reads and edits answer with what the model needs next](../decisions/D87.md): an offset past the end fails after a read too, a re-read after an own edit shows the changed lines, a 6 KB head, an
  overlapping read ends with the whole range, a missed edit names the nearest lines and a repeated one every match line.
- D88 [Session file state and main-session cache TTL](../decisions/D88.md): the read/write state of a session survives -c and reopen; messages cache for 5 minutes, a turn start after 4 idle minutes
  for 1 hour, and the 1 hour anchor sits only where a 1 hour tail was written (a 1 hour miss discards 5 minute hits).
- D89 [Shell output: binary, even cut, hints](../decisions/D89.md): an output that is binary as a whole is one line `[binary output, N bytes]` (N before pwsh's lossy decode); a cut keeps the same room
  and lines (25) for head and tail; a recursive listing into ignored folders hints at glob, a file read at read, and the working folder repeated before paths is left out once.
- D90 [Reads keep their room, the log knows old sessions' files, agent_output says once](../decisions/D90.md): a read keeps its own 8 KB in a crowded step (7 KB head, 512 B note room); edit after a
  reopen falls back to the session log when `<id>.files.json` lacks a file (known unless modified after the last read/write/edit); a repeated agent_output answers `[already returned in call X]` until
  a compaction
- D91 [Shell hints and search notes say only what is true](../decisions/D91.md): listings judged per path repo, read hint only for a plain read and find_tools named only for unloaded tools, binary
  size of the file read or "about N", grep names the limit actually hit, skipped entries counted only within the glob's reach.

