**G9. Plugin API before the first public tag (E1, A4).**
- a. Freeze `v1` as it is.
- b. Now: `#[non_exhaustive]` on every type `v1` re-exports, constructors instead of struct literals, `Tool::effect()` (G5), a progress call in `ToolCtx` (streamed shell output), and `ToolOutput`
  holding parts (text now, image later) behind the same constructors.
- c. Call the plugin API unstable for every 0.x release in `docs/plugins.md` and check `api = 1` from `plugins.toml` at build time.
- Recommended: **b and c**. The only plugin in this repo is the template; after a public tag the same change breaks every plugin author.

**G10. Session index (D1, D2).**
- a. `sessions/<slug>/index.json`: per log name its size, mtime, title, turns, last time, unfinished state; a log whose size and mtime match is not opened (the scheme `config/index.rs` already uses
  for tool files). `latest` picks the highest id from the file names.
- b. No index: read the header line and the last 64 KB of each log. No new file; the title needs the first user message, so two reads per log, and the turn count becomes approximate.
- c. Append a `summary` event at each turn end and read the tail. A trace format change.
- Recommended: **a**, with the lists loaded on a worker thread in both UIs, and one pass for a resume (`replay`, header data and append position from the same parsed events).

**G11. Approval of writes and commands.** The efficiency plan left it out ("not asked"); the release review listed it as opt-in.
- a. Stay with `PreToolUse` hooks only.
- b. Opt-in `approvals`: `off` (today), `ask` (a `Write` or `Run` call waits for the front end's yes), with an allow list of command prefixes and paths in settings. Needs G5 b and one inbox message
  kind; `-p` and `serve` answer through the same channel or refuse.
- Recommended: decide after G5; **b** is small once tools declare effects.

**G12. `AGENTS.md` of a project that is not trusted (E2).**
- a. Keep: it is text, and PLAN.md D12 says the project's files load.
- b. Same rule as every other project file: nothing loads until `/trust`; the note that already names the untrusted project also names the skipped `AGENTS.md` files.
- c. Load, and show the files once as a note.
- Recommended: **b**: one rule, "an untrusted project supplies nothing".

**G13. Unix (B6).**
- a. v0.1 is Windows only; the README says so and the Linux CI job stays as a compile and test check.
- b. A Unix backend: secret store (Keychain, libsecret or a passphrase file), process group kill, liveness with start time, 0600 and 0700.
- Recommended: **a** for the first tag, b as its own phase after it. b needs the owner's OK for whatever the secret store requires.

**G14. PLAN.md (F2).**
- a. Keep one file.
- b. `ARCHITECTURE.md` (current state only: crates, layers, threads, contracts, files on disk, under 12 KB), `docs/decisions/D01.md` to `D53.md` (moved as they are), and `PLAN.md` keeps the status
  table and a one-line index of decisions. `AGENTS.md` then says "read ARCHITECTURE.md first, a decision file when you touch its area".
- Recommended: **b**. No behaviour changes; the file every agent session reads first shrinks from 88.8 KB to at most 12 KB.

