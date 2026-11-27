## 1. Verdict

The base is sound and stays: the module layering holds (one upward import found in the core's `src`), the five contracts are small traits, the system prompt and tool list are frozen per session, the
log is append-only and written before a front end sees an event, tools load through `find_tools`, executable project files are gated by trust, the TUI loop is throttled (33 ms frame, 5 s idle wait),
the GUI idles at 0 ms CPU over 30 s (`docs/perf.md`), secrets print as `<redacted>`.

Seven weaknesses, in the order they matter:

1. **Tool calls of one step race.** Every call of a step starts at once and `edit` and `write` read and write whole files with no lock: edits are lost while every call reports success.
2. **Files under `~/.fast-harness` are shared by several processes with no lock.** Nine separate temp-then-rename writers, whole-file read-modify-write, save errors dropped.
3. **Three turn runners and two event paths.** `service`, the GUI and the TUI each run turns, queue steers and handle the end of a turn their own way; a transcript is built by one function live and
   another on replay.
4. **Reading sessions costs the size of every log.** Listing parses each log in full; a resume parses one log three times; both run on the UI thread.
5. **The plugin API freezes internals.** `ext::v1` re-exports the core's own types, none can grow without breaking plugins, and the tool contract has no place for effects, progress or non-text output.
6. **Process-wide registries** hold what belongs to one runtime or one session.
7. **Rules held by convention only**: layering, the 50 and 500 line limits, `version` in files, and a plan file every agent must read that is 88,839 bytes.

