## 5. Gates: the owner chooses

**GR1. Who owns the sessions on the host.**
- a. The window is the host: remote works only while the Fast Harness window is open on PC1.
- b. A daemon owns every session and each UI, the local one included, is a client of it. Sessions survive a closed window. It reverses "no daemon" (`docs/architecture-plan.md` section 3, D49) and
  rewrites the local path of both UIs.
- c. The hub lives in the core, so any process that runs a `Service` can host: the window when a setting is on, and `fast-harness host` for a machine without a screen. A session another process runs
  (a TUI in a terminal, a `-p` worker) is listed with a "limited" mark and followed through the existing lock, inbox and log tail.
- Recommended: **c**. Nobody who leaves remote off pays for it, "no daemon" stays true, and a headless host is the same code.

**GR2. Wire format.**
- a. ACP v2 as `serve --stdio` speaks it. It exists, and outside editors may speak it, but its replay is lossy and the client would need a third reducer next to `apply` and `from_trace`.
- b. Our own events and log records in a JSON-RPC envelope, decoded into the two reducers that exist. Costs a decoder and a round trip test over every `AgentEvent` variant.
- c. The host sends drawn rows or transcript diffs. The client is the simplest, but the traffic grows, a phone layout is decided by the host, and it is a new diff protocol.
- Recommended: **b**; ACP stays as it is for editors.

**GR3. Transport.**
- a. WebSocket with `tungstenite` 0.30.0 (2026-07-11): synchronous, one two-way connection, passes Cloudflare on every plan **[agent]**. A new crate on both sides (it also brings `sha1`,
  `data-encoding` and others not in the lock today); no compression (permessage-deflate is not supported **[agent]**); a bearer token on the upgrade request is not shown in Cloudflare's Managed OAuth
  documents **[unverified]**.
- b. Plain HTTPS: one long `GET` answered as Server-Sent Events, and one short `POST` per command. The client needs no new crate: it is `http::Transport` plus `sse.rs`, so it is tested with
  `ScriptedTransport` like a model call. The host needs a small HTTP/1.1 server (parsing with `httparse`, which the lock already holds through `ureq-proto`). Cloudflare Tunnel streams a response as it
  arrives when its type is `text/event-stream`, and a silent stream must send something within 125 s **[agent]**; the plan sends a comment line every 25 s. A bearer token on plain HTTP is the
  documented Managed OAuth path **[web]**.
- c. JSON lines over raw TCP. The least code, but it does not pass Cloudflare's HTTP proxy, so it fits a private network only.
- Recommended: **b**, confirmed by the spike of phase R0 (measured delay of one delta through the tunnel); **a** if the spike shows SSE is buffered or cut.

**GR4. Reach and login.**
- a. Cloudflare Tunnel plus Access, as dsh-remote runs today. Login providers: Google is set up; Facebook, GitHub, one-time PIN and passkeys can be added **[web]**. A native app signs in through
  Access "Managed OAuth": the system browser opens, the user logs in, the app gets a token that refreshes without asking (default 15 minutes, policy checked again at each refresh) **[web]**. Nothing
  but our app is installed on the client. Limits: Managed OAuth is an open beta **[agent]**; the free Zero Trust plan has 50 seats **[agent]**; Cloudflare ends TLS at its edge, so it can read the
  session text **[agent]**.
- b. Tailscale: a private WireGuard network, encrypted end to end, login with Google, Apple, GitHub, Microsoft or a passkey, no Facebook, 6 users on the free plan **[agent]**. The host listens on its
  tailnet address and our app needs no login code. Costs: the Tailscale app runs on every machine and phone (its memory on PC2 is not measured) and takes the phone's VPN slot.
- c. Our own account system and relay with end-to-end encryption. The best privacy with nothing else installed, and by far the most work and the most risk (our own cryptography).
- Recommended: **a** as the default path, and the same binary accepts a plain address for **b** or a LAN ("direct mode": pairing only, documented as safe only inside WireGuard or a trusted LAN). If
  session text passing through Cloudflare in the clear is not acceptable, choose b.

**GR5. A second lock at the host (pairing).**
- a. None: whoever passes the login is in.
- b. Each device is paired once: the host window shows a short code valid for 5 minutes, the client sends it, and gets a random 256-bit device token the host stores hashed. Every later request needs
  the login and the token. A device can be revoked.
- c. As b, and every new connection also waits for a click on the host.
- Recommended: **b**. A stolen Google session or a wrong Access policy alone then runs nothing on PC1.

**GR6. What a remote device may do.**
- a. Everything the local window does, settings and accounts included.
- b. Work with sessions only: list, open, new session in a folder the host already knows, prompt, steer, queue, pause, stop, resume, answer approvals, model and effort of a session. Not served:
  accounts, settings files, `/trust`, the `approvals` and `allow` settings, panels.
- c. As b, plus a "view only" switch per device.
- Recommended: **c**.

