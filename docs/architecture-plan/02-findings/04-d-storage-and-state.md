### D. Storage and state

- # D1; Finding: `session::list` parses every log in full to show a title and a turn count; `latest` (behind `-c`) does the same to pick one id. 6 ms per MB: 50 logs of 300 KB 103 ms, 200 of 300 KB
  359 ms, 200 of 1 MB 1,216 ms.; Evidence: **[measured]** `fast-harness sessions`, release build of HEAD, seeded homes, median of 3, warm file cache. `session.rs:122-145`; Sev: M
- # D2; Finding: A resume parses the log three times (`replay`, `read`, `open_append`), the GUI a fourth.; Evidence: **[read]** `agent/conversation.rs:102,104,116`, `gui/app.rs:174`; Sev: L
- # D3; Finding: One damaged line that is not the last makes a session unreadable (known from the release review).; Evidence: **[read]** `trace/reader.rs:37-41`; Sev: M
- # D4; Finding: Process-wide state: custom providers (never removed, ids leaked for `&'static str`), the live model table, the children of every session id (never pruned), the installed plugins. A
  trusted project's provider stays for every other workspace of the process; two runtimes in one test process share them.; Evidence: **[read]** `llm/custom.rs:155-175`, `llm/anthropic/live.rs:68`,
  `agent/children.rs:49-54` (no `remove` in the file), `ext/mod.rs:53`; Sev: M
- # D5; Finding: A cancel is seen only when a chunk arrives; a read may wait 600 s. Before the first byte, and on a provider that sends no pings, Stop does nothing until then.; Evidence: **[read]**
  `llm/anthropic/mod.rs:98-101`, `net.rs:18,45`; Sev: M

