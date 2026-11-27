## 3. What exists today

- Piece One turn runner for the GUI, the TUI and `serve`; State: done (D59); Where: **[read]** `service/mod.rs`, `service/turn.rs`
- Piece A turn's events go to exactly one `Sink` (`Box<dyn FnMut(AgentEvent) + Send>`) given at `Service::start`; State: so a second viewer gets nothing; Where: **[read]** `service/turn.rs:45,71`
- Piece The GUI builds the agent on its UI thread and hands it over through `GuiHost`; State: a remote start must pass through the UI thread too; Where: **[read]** `fast-harness-gui/src/host.rs`,
  `turn.rs:196-239`
- Piece JSON form of every `AgentEvent`, schema 1; State: encoder only, no decoder; Where: **[read]** `service/json.rs:55`
- Piece Typed log records with serde both ways; State: done (D61); Where: **[read]** `trace/record.rs`
- Piece `Transcript::apply` (live) and `Transcript::from_trace` (replay), held equal by a parity table; State: done (D61); Where: **[read]** `view/mod.rs:209`, `view/replay.rs:58`
- Piece JSON-RPC 2.0 server over any writer, one line per message; State: stdio is the only transport; Where: **[read]** `service/rpc.rs:17-33`, `args.rs:382`
- Piece ACP v2 methods: list, new, resume with replay, prompt, cancel, steer, follow-up, pause, continue, approve, config; State: replay is text and tool calls only; Where: **[read]**
  `docs/service.md`
- Piece Sessions of another process: lock file, inbox file, log tail every 250 ms; State: no live deltas, no approvals; Where: **[read]** `docs/service.md` "Session coordination", D49
- Piece HTTPS client with a streaming body and an SSE parser; State: used for model calls; Where: **[read]** `http.rs` `Transport`, `sse.rs`, `net.rs`
- Piece Browser sign-in with PKCE and a loopback callback; State: for Claude accounts; Where: **[read]** `accounts/oauth.rs`, `accounts/oauth/callback.rs`
- Piece Platform backends; State: `windows/` only; `unsupported/` elsewhere; `protect` refuses off Windows on purpose; Where: **[read]** `platform/mod.rs`
- Piece GUI idle cost; State: private working set 18.1 to 18.2 MB, 31.2 ms of CPU in 30 s; Where: **[read]** `docs/perf.md` phase 24C, 25B
- Piece Crates in `Cargo.lock` that matter here; State: present: `rustls` 0.23.46, `rustls-platform-verifier` 0.7.1, `webpki-roots` 1.0.12, `ring` 0.17.14, `httparse` 1.10.1, `http` 1.5.0, `flate2`
  1.1.11, `miniz_oxide` 0.8.9; absent: `tungstenite`, `tiny_http`, `sha1`, `data-encoding`; Where: **[read]** `Cargo.lock` (688 packages)
- Piece Cloudflare Tunnel, Access with Google login, a portal with users, roles and machine assignments; State: live for DSH on pc1; Where: **[read]** `repos/dsh-remote/docs/design.md`

