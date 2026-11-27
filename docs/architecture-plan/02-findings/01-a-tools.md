### A. Tools

- # A1; Finding: Eight `edit` calls of one step on one file: all eight report `Replaced 1 occurrence`, one edit is in the file. 40 of 40 rounds, with a 120 byte file and with a 320 KB file.; Evidence:
  **[run]** `tests/parallel_edits.rs` (ignored until fixed; fails with `left: 1, right: 8`). Cause: `agent/tool_run.rs:128-141` spawns every call; `tools/edit.rs:51-71` reads then writes.; Sev: H
- # A2; Finding: The same race orders nothing: `write` then `shell` on that file in one step run at once.; Evidence: **[read]** `agent/tool_run.rs:128-141`; Sev: H
- # A3; Finding: `write` and `edit` truncate in place (`std::fs::write`): a kill in the middle leaves the user's file cut.; Evidence: **[read]** `tools/write.rs:50`, `tools/edit.rs:70`; Sev: M
- # A4; Finding: The `Tool` contract returns one text and nothing else: no effect (reads, writes, runs), no progress while it runs (shell output shows only at the end), no image or structured part.
  `Block` has no image either.; Evidence: **[read]** `tools/mod.rs:64-100`, `types.rs:21-51`; Sev: M
- # A5; Finding: `shell` has no background form ("do not start background servers here") and file changes have no undo.; Evidence: **[read]** `tools/shell.rs:44-48`, `tools/write.rs:37-62`; Sev: M

