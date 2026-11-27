### Phase 12: output diet

- One budget per result, set before the first send: default 8 KB (`toolOutputBytes`), per tool override. Over budget, the full text goes to `<session>.out/<callId>.txt` and the result ends with `[full
  output: <path>, <bytes> bytes, <lines> lines; read it with offset and limit or grep it]`.
- `read`: whole lines from `offset` up to the budget, then `[lines a to b of n; continue with offset b+1]`; no head-and-tail cut. Lines inside a range an earlier call of the session already returned
  (same path, size and modified time) answer `[unchanged since call <id>]`; a read without `offset` and `limit` is a 6 KB head (D83, D87).
- `grep`: default 50 matches, grouped by file, then `[n more matches in m files]`. `glob`: default 100 paths.
- `shell`: 2 KB head and 6 KB tail (errors are at the end), spill file for the rest.
- `subagent`: the answer up to the budget plus the stats line.
- `find_tools`: default 5 stays; the model may pass `limit`.
- Trace: `tool/result` gains `bytes` (full size) and `spilled`. `view::tool_detail` shows the spill path.
- Acceptance: on the phase 10 fixture (a 60-step session with ten large results) prompt tokens at step 60 fall by at least 50%; no result in the log exceeds its budget.

