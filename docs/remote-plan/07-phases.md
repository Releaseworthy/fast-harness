## 7. Phases

Sizes are estimates (S, M, L), not measurements.

- Phase R0; Content: Spikes, throwaway code: (1) a Rust command signs in to a test Access app through Managed OAuth (registration, PKCE, loopback), then reads an SSE stream and sends a POST through
  the tunnel, with the delay of one delta measured; the same for a WebSocket upgrade; (2) the list of events that are logged and those that are live only; (3) Android hello: a Slint screen with a text
  input, one HTTPS call to the host, memory and Telex typing on a real phone; Gates: GR3, GR4, GR8; Size: S; Proof it is done: A page of numbers in `docs/perf.md` and a yes or no for GR3 b, GR4 a and
  GR8 a
- Phase R1; Content: The hub: sequence numbers, fan-out, the step buffer, subscriptions; the GUI and the TUI take their events from it; a turn started by one subscriber shows for all; Gates: GR1;
  Size: M; Proof it is done: Scripted turns: two subscribers get the same events in the same order; resume after sequence N; idle numbers unchanged
- Phase R2; Content: The wire: decoder for schema 1 events, history pages from log records, coalescing, the method table, the capability check; `docs/remote.md` with the format; Gates: GR2, GR6; Size:
  M; Proof it is done: Every `AgentEvent` variant survives encode and decode; a transcript built over the wire equals the local one in the parity table; a page that starts at a turn boundary replays
  cleanly
- Phase R3; Content: The host: listener on loopback, pairing, device table, audit file, view-only switch; the window's Remote page; `fast-harness host`; Gates: GR3, GR5; Size: M; Proof it is done: Two
  real processes over a real socket; malformed and oversized requests end as errors, never a panic; a revoked device is refused at its next request
- Phase R4; Content: The desktop client: backend seam in the GUI, hosts in the sidebar, reconnect with backoff and resume, the offline states; token kept with DPAPI; Gates: GR7; Size: L; Proof it is
  done: A host and a client with separate homes on one PC run a scripted turn end to end, approvals included; a real-window pass; the budget table filled in
- Phase R5; Content: Reach and login: one Access application and tunnel route per machine, Managed OAuth on, sign-in in the client, a setup script, the direct mode text; Gates: GR4; Size: M; Proof it
  is done: PC2 over the internet: sign in, pair, list, open, prompt, approve; traffic measured against the budget; a machine that is off shows as offline
- Phase R6; Content: The Unix backend for Linux and macOS (process group, liveness, interrupt, open, folder, secret per GR11), CI test jobs, release files; Gates: GR10, GR11; Size: L; Proof it is
  done: The R4 test passes on Linux and macOS runners; one real machine of each is used once
- Phase R7; Content: The Android client: a phone layout, sign-in through the browser with a custom scheme, token storage, reconnect on return; Gates: GR8; Size: L; Proof it is done: On a real phone:
  list, open, prompt, approve, Telex typing; memory and CPU written down
- Phase R8; Content: The iOS client from the same crate: Xcode project, sign-in, Keychain, TestFlight; Gates: GR8, GR9; Size: L; Proof it is done: The R7 list on a real iPhone. Needs a Mac and the
  Apple Developer Program
- Phase R9; Content: Notifications, the machine list from the portal, the Trace page over remote, the TUI as a client; Gates: GR12; Size: M; Proof it is done: per item

R1 to R3 change no format on disk except the new files under `<home>/remote/`. R1 touches both UIs, so it ends with a real-window and a real-terminal pass.

