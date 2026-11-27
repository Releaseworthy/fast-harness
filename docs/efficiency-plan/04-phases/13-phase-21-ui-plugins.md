### Phase 21: UI plugins

Owner, 2026-11-12: "ui plugin thì bắt buộc người dùng phải build lại hả (nếu phải build lại thì có thể tạo github action chuyên build cho người dùng tạo plugin được không)". Three levels. The first
two need no build; the third needs one, and a GitHub Action does it.

21A, panels (no build, in the default binaries):
- `panels/*.json`: `{"id", "title", "icon", "where": "tab" | "sidebar", "command", "args"}`. The command starts when its panel is first opened and speaks JSON lines: it sends a view tree made of a
  fixed widget set (text, markdown, button, input, select, checkbox, list, table, progress, row, column) and receives the events (click, submit, change) and the session events it subscribes to.
- One generic Slint component compiled into the GUI draws the tree with the theme's roles; the TUI draws the same tree as text. Settings lists every panel with an "Open" action.
- Budget: no process before a panel opens; GUI idle RAM, CPU and GPU use held (measured before and after in `docs/perf.md`). Exe size is secondary: the first budget was 150 KB more in
  `fast-harness-gui.exe`; the shipped +328,192 bytes was accepted by the owner on 2026-11-12 (PLAN.md D46).
- Tests: a scripted panel process; an unknown widget type shows as a note; a process that dies shows its last stderr line.

21B, `.slint` files (no build, a second GUI binary):
- `fast-harness-gui --export-ui <dir>` writes the built-in `ui/*.slint` files. The variant `fast-harness-gui-live` (cargo feature `ui-files`) loads the UI from `~/.fast-harness/ui/` at start and on
  Reload, so a user changes any layout, widget or page in a text editor.
- `docs/ui-contract.md` lists every property and callback of `MainWindow` the Rust side uses. A file that does not compile, or misses part of the contract, is reported and the built-in UI is used.
- Spike first, numbers into `docs/perf.md`: (1) a build with Slint's `live-preview` feature, which keeps the typed Rust API; check whether it can read a user folder instead of the source path of the
  build machine, since Slint documents it for development; (2) otherwise `slint-interpreter` with bindings by name. Measure exe size, cold start and idle memory against the precompiled GUI.
- `slint-interpreter` is a new crate: a D1 row with the spike numbers. `fast-harness-gui.exe` never links it.

21C, native plugins built by a GitHub Action (for what files cannot do: a tool, provider or panel written in Rust, `.slint` components compiled in):
- `fast_harness_core::ext`: a plugin crate exposes `pub fn register(ext: &mut Ext)` and adds tools, providers, in-process hooks and panels. `Ext` carries an API version; a plugin written for another
  major version fails to compile.
- `plugins.toml` lists the plugins (`name`, `git` or `path`, `rev`); the `build.rs` of a small `fast-harness-plugins` crate generates `register_all` from it. An empty list generates nothing, so the
  official binaries stay as they are.
- `.github/workflows/build-custom.yml` in this repo, a reusable workflow (`workflow_call` and `workflow_dispatch`) with inputs `ref` (a Fast Harness tag), `plugins`, `ui` (a folder of `.slint`
  overrides) and `targets`: it checks out Fast Harness at `ref`, writes `plugins.toml`, runs the gates, builds the release binaries, uploads them as artifacts and, on a tag, attaches them to the
  caller's release.
- A template repository `fast-harness-plugin-template`: one plugin crate, a workflow of about ten lines that calls `build-custom.yml`, a README. A user presses "Use this template", pushes, and
  downloads the binaries from the run or the release, with no Rust toolchain or MSVC on their machine.
- Standard hosted runners are free for a public plugin repository (section 2); a private one uses its owner's included minutes.
- The same workflow builds the official releases; the repo has no workflow today.
- Not checked: that the `windows-latest` runner has the MSVC toolchain `ring` needs, and how many minutes a release build takes there. The first run answers both.
- Safety: a native plugin runs inside the process with the user's rights; the workflow builds only what the caller's repository lists, pinned by `rev`.


