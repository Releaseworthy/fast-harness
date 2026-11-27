Open after phases 25 to 31 (2026-11-13; each phase's decision file has the detail):
- 25 (D59): a panic while `-p` builds its agent is still unguarded (the build stays on the main thread to keep its output bytes); Ctrl+C in `-p` through the service not tried by hand; a crash log line
  written by a real panic in the window was not checked.
- 26 (D60): the index has a threads test but no two-process test; the sidebar's "Loading sessions…" row was not caught in a real capture; the TUI's waiting mark on the Sessions screen cannot be
  reached for the shown session's own turn (Ctrl+O is refused while a turn waits); the TUI open on a worker was not seen in a real terminal.
- GUI: a session closed while a call waited for approval replays that row as "running" (not investigated); once, after a workspace switch, a session's transcript stayed empty after a turn with 11 tool
  calls (out/fh-final/13-jobs-later.png), not reproduced in four tries at 9efac3c.
- Later the same day (D65 to D70, all reviewed by Opus high, 847 passed at 625a3c6): idle CPU with the composer focused after 10 turns went from 125 to 172 ms per 30 s to 0 (the caret rests after the
  system caret timeout, the 200 ms window-state timer is gone, 625a3c6; docs/perf.md); a thumbnail decodes only up to 12 MP (465cd70), yet a 4000x3000 png still peaks near 147 MB private while it
  decodes (Slint decodes full size; a row-by-row decode needs the `png` crate as a direct dependency, owner's call); images over the caps are refused, not downscaled (a downscale needs an image crate,
  owner's call); the caret rest is unchecked with an IME and with the approval prompt arriving during a rest; drag-and-drop and the file dialog not clicked in a real window; no real terminal pass of
  the TUI views.
- 28 (D61): `trace/detail.rs` and `trace/report.rs` read `data` by key (inside `trace/`, allowed); a log line that lacks a required key is skipped where the untyped readers half-read it.
- 29 (D62, D63): themes are not on the shared `version` and `enabled` header and each loader still does its own walk; panel ids and MCP server names are now held to 64 characters; `Extensions` built
  without a home (library and test use) is not gated by trust; a `PreModelRequest` hook cannot add headers.
- 31, approvals (D64): Shift+Tab in the approval prompt checked only on the software backend; the TUI marks a kept call in the warning role, the GUI in dim (both with mark and word); the PNG captures
  of `scripts/console.ps1` are cut at 900 x 480 (the text captures are whole).
- Not started: the Unix backend (G13 a: after the first tag).
- Drive F: ran out of space once during phase 29 (`target/` was about 48 GB): only cargo's incremental caches were deleted.

Open from phases 22 and 23:
- `scripts/live-smoke.ps1`: run on 2026-11-13 after a second account was signed in, 6 of 6 at 4b5e0b0 and again at 6aae0c9.
- Linux ran only in CI (the secret store tests are skipped there); macOS not at all. The symlink path and the Unix permission copy of `tools/atomic.rs` have no test.
- `Workspaces::save` merges against the file, but does not refresh its own list: a folder this process added and another process removed is added again by this process's next save.
- Still written with plain `fs::write`: `config/index.rs` (the `index.json` cache), `reflect/patch.rs`, `app/reflect.rs`, and the write-once files of `tools/budget.rs` (spill) and `trace/wire.rs`
  (wire capture).
- On Linux `session::lock::live_lock` still removes a lock it judges stale without the re-read (the start time is unknown there).
- MCP tools are serial now (effect `Run`); a server's read-only tools could be declared `Read` through a setting.

