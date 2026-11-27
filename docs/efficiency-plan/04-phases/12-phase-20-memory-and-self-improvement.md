### Phase 20: memory and self-improvement

- `memory/<cwd slug>/MEMORY.md` (an index of at most 2 KB, one line per note) and `notes/*.md`. The index is a second system block after the stable one, with its own breakpoint, so the stable block
  stays shared across sessions. No memory tool: the system prompt names the folder and the model uses `read`, `write`, `edit` and `grep` on it.
- Free signals, counted from the logs by `stats --all`: results clipped, repeated reads of one file, `not loaded yet` errors, failed edits, non-zero shell exits by command, steps per turn,
  compactions, cache rewrites.
- `fast-harness reflect [ID]` and `/reflect`: one subagent on the cheapest configured model reads the stats and a digest of the trace (not the transcript) and proposes edits to memory notes, AGENTS.md
  lines, skills and tool overrides as a diff; `"selfImprove": "ask" | "auto" | "off"` (default `ask`). Nothing runs by itself at turn end.
- The `Stop` and `PreCompact` hooks let a user plug in another memory system.

