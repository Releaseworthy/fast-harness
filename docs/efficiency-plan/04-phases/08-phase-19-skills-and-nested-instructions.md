### Phase 19: skills and nested instructions

- `skills/<name>/SKILL.md` (Agent Skills format), user and project. The system prompt gets one line: `Skills: a, b, c (load one with find_tools)`, names only, at most 1 KB, then `and n more`.
  `find_tools` matches skills by name and description and returns the body, at most 20 KB, with the folder path for its other files.
- AGENTS.md: from the repository root to the working directory stays in the frozen system prompt, cap `agentsBytes` (default 32 KB as today). A folder below the working directory that has its own
  AGENTS.md has it appended (at most 6 KB) to the first tool result that touches a path inside it, once per session; the loaded set is rebuilt from the log on resume and listed in the compaction
  summary.

