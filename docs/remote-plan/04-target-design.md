## 4. Target design

```
client: desktop GUI (Windows, Linux, macOS), later TUI, Android, iOS
  remote backend = http::Transport + sse.rs + wire decoder -> Transcript::apply / from_trace
        |  HTTPS: GET /v1/events (text/event-stream)   POST /v1/rpc (JSON-RPC 2.0)
  Cloudflare Access (login, policy per machine) -> Cloudflare Tunnel -> cloudflared on the host
        |  HTTP on 127.0.0.1:<port>, never another interface by default
host: the Fast Harness window, or `fast-harness host` without a window
  remote listener -> device check, capability check, audit -> service::hub -> service::Service -> agent
```

The parts, each tied to a gate of section 5:

- **Hub** (GR1): a new module in the `service` layer. Every event of every session passes through it and gets a sequence number. Subscribers are the local UI (in process) and each remote connection.
  It keeps the events of the step in flight in a bounded buffer, because everything older is already in the session log; a client that reconnects asks for "everything after sequence N" and gets the
  buffer, or a "reset" that makes it open the session again. Which events are written to the log and which are live only must be listed first (phase R0): only `ToolProgress` is documented as live only
  (D58).
- **Wire format** (GR2): live events are the schema 1 objects `service/json.rs` already writes, wrapped as `{"seq","session","event"}`; history is the session's own log records. The client decodes
  them back to `AgentEvent` and `TraceEvent` and feeds the two existing reducers. A reader skips a `type` it does not know, as `docs/service.md` already rules, so a newer host does not break an older
  client.
- **What a client subscribes to**: full events only for the session it shows. For every other session it gets state changes only (running, idle, waiting for an approval, title). This is the main
  bandwidth rule.
- **Coalescing**: the host merges adjacent deltas of the same kind and call for one session and flushes every 50 ms or 4 KB. The transcript is the same; the client wakes and repaints at most 20 times
  a second, which is what a weak PC2 needs.
- **History in pages**: opening a session returns the newest turns first, sized to one screen and a little more; older turns load when the user scrolls up. The reducer must be shown to start cleanly
  at a turn boundary (a test in R2).
- **Commands**: the JSON-RPC methods `serve` already has, plus `_fh/open` (history page), `_fh/sessions` (every directory, from the session index), `_fh/workspaces` and `_fh/usage` (names and
  percentages, never a credential).
- **Commands on the host window**: a remote command is posted to the UI thread and runs the same function as the local button, the way events already arrive there (`turn.rs:227-239`). A turn started
  remotely appears in the host window, and the reverse.
- **Security at the host**: off by default; a mark in the title bar while on; a list of connected devices with a cut button; a device table of hashed tokens under `<home>/remote/` written through
  `store::update`; an audit file with one line per connection, pairing and command (method, session, device, never content); five wrong pairing codes void the code. Accounts, tokens, wire capture and
  settings files are never served.

