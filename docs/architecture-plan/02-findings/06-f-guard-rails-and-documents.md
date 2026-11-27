### F. Guard rails and documents

- # F1; Finding: No test or CI step checks the layering, the 50 line function limit or the 500 line file limit. One upward import (`tools` uses `trace::now_ms`); `config`, `events`, `keys`, `net` and
  `theme` are in no layer of `lib.rs`. About ten functions outside tests are over 50 lines; `run_tools` (73) and `execute` (56) were read.; Evidence: **[run]** import matrix and a line count script;
  `tools/mcp/mod.rs:83`, `agent/tool_run.rs:42-114,119-174`, `.github/workflows/ci.yml`; Sev: L
- # F2; Finding: `PLAN.md` is 88,839 bytes in 199 lines (decision cells of several thousand characters) and `AGENTS.md` tells every agent to read it first. `http.rs:1-2` still says WinHTTP.; Evidence:
  **[run]** file sizes; **[read]** `http.rs:1-2`, `net.rs:1`; Sev: L

Checked and left alone: per-delta model work in the GUI (10 to 17 microseconds at 500 items, `docs/perf.md` E5; the paint cost per delta is still unmeasured), the GUI's 200 ms window timer and 1 s
usage loop (idle CPU measured at 0 ms), the TUI redraw loop, MCP servers shared by the sessions of one process (a choice, to be written in `docs/extending.md`).


